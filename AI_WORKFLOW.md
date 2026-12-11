# Assistant workflow for c2pa-cpp

The C++ wrapper calls the native C interface supplied by c2pa-rs. Use this guide
for application integration and repository changes; check current declarations,
implementations, and tests before relying on behavior.

## Read first

Read the sections for your task and the linked contracts, not necessarily the
whole guide. Library behavior and native ownership changes require the relevant
contracts from both parts. Tests and examples follow application ownership rules.

| Task | Read |
| --- | --- |
| Integrate an application | [Integration](#integrate-into-an-application), [deployment](#deploy-an-application), and [integration checklist](#integration-checklist) |
| Run repository examples | [Existing examples](#run-the-existing-examples) |
| Read or validate an asset | [Concepts and validation](#concepts-and-validation), [reading](#read-an-asset), [ownership](#ownership-and-lifetimes), and [errors](#error-handling-checklist) |
| Manage memory in an application | [Memory handling for library users](#memory-handling-for-library-users) and [ownership](#ownership-and-lifetimes) |
| Configure or sign | [Configuration and signing](#configure-build-and-sign), [credentials and trust](#timestamping-trust-and-signing-credentials), and [ownership](#ownership-and-lifetimes) |
| Work with provenance or archives | [Ingredients and archives](#ingredients-resources-actions-and-archives) and [ownership](#ownership-and-lifetimes) |
| Add callbacks or cancellation | [Callbacks and threads](#callbacks-cancellation-and-threads) and [ownership](#ownership-and-lifetimes) |
| Change library code | [Source of truth](#repository-and-source-of-truth), [change scope](#change-scope-and-conventions), [builds](#build-workflows), [tests](#tests-and-sanitizers), and relevant Part 1 contracts |
| Change native resource handling | [Memory handling for library writers](#memory-handling-for-library-writers), [native boundary](#changing-the-native-boundary), [ownership](#ownership-and-lifetimes), and [tests](#tests-and-sanitizers) |
| Write a binding to a native C function | [Binding workflow](#writing-bindings-for-the-c-foreign-function-interface), [native contracts](#changing-the-native-boundary), and [memory handling](#memory-handling-for-library-writers) |
| Debug local Rust changes | [Local checkout workflow](#debug-with-a-local-c2pa-rs-checkout) |
| Add a public feature | [End-to-end feature workflow](#add-a-public-feature-end-to-end) and [feature checklist](#public-feature-checklist) |
| Change documentation or tooling | [Documentation and examples](#documentation-and-examples) and relevant contracts |
| Finish a contribution | [Final checklist](#final-checklist) |

## Part 1: Using the library

### Integrate into an application

- Require C++17 and CMake 3.27 or newer. Follow the
  [integration example](README.md#using-c2pa_cpp), pin `GIT_TAG` to a selected
  release or commit, link `c2pa_cpp`, and include `c2pa.hpp`.
- Set C++17 on the application target, for example with
  `target_compile_features(myapp PRIVATE cxx_std_17)`; the dependency does not
  select the parent project's language standard.
- Wrapper and native `c2pa_c` versions are separate; both are specified in
  [CMakeLists.txt](CMakeLists.txt). Use the pinned prebuilt native library unless
  asked to build local Rust sources.

### Deploy an application

- Deploy both shared libraries. Linking successfully does not prove runtime
  library discovery works; test the deployed executable with a signed asset.
  Repository test-library copying is not an installer. Check
  [deployment notes](ci-cd/amalgam-build.md) against current CMake targets.

### Run the existing examples

- Run `make examples` from the repository root for complete
  [example applications](examples/).
- For new or changed examples, follow [documentation and examples](#documentation-and-examples).

### Concepts and validation

- A manifest describes provenance and a signature. A manifest store contains
  manifests; `active_manifest` identifies the active one, not necessarily an
  ingredient's manifest.
- Reading without an exception does not establish trust. Inspect
  `validation_state` and diagnostics, then apply an explicit acceptance policy.
  `Valid` is not `Trusted`; configured trust anchors affect the result. Never
  disable verification or trust checks to make production input acceptable.
- A `Builder` is an unsigned working store; an archive is not a signed asset.
  Resources are referenced binary content, not ingredients.
- Configure trust in the verifying context; see
  [credentials and trust](#timestamping-trust-and-signing-credentials).

### Memory handling for library users

- Let wrapper destructors and standard containers release their owned memory.
  Do not manually free native handles owned by wrappers or keep raw native
  pointers beyond their owner's lifetime.
- Prefer local objects for scoped cleanup. Use smart pointers when ownership
  must extend beyond one scope; share context providers with readers and builders.
- Keep borrowed storage alive: reader input streams until reader destruction,
  explicit signers and signing streams throughout synchronous signing, and
  callback targets until their native owner is destroyed.
- Declare caller-owned streams before readers so readers are destroyed first.
  Shared contexts do not keep streams or unrelated callback targets alive.
- After moves or consuming-call failures, follow
  [ownership and lifetimes](#ownership-and-lifetimes) before reusing an object.

### Ownership and lifetimes

Use local variables and smart pointers for scoped cleanup. Wrapper destructors
free native resources; do not manually free wrapper-owned handles.

| Object or operation | Contract |
| --- | --- |
| `Reader` and `Builder` context | Use `std::shared_ptr<IContextProvider>`. The wrapper retains the provider and its callbacks. |
| `Settings` passed to context construction | Borrowed by reference. Later edits do not reconfigure existing contexts; create a new context. |
| Signer moved into a context | Treat it as transferred once registration begins, even if registration fails. A builder validity check before registration leaves it unchanged. |
| Explicit `Signer&` in `Builder::sign` | Borrowed for the call, not transferred. |
| Caller-owned reader stream | Declare it before the reader so the reader dies first. Shared context ownership does not keep the stream alive. |
| Synchronous signing streams | Keep them alive for the call. The preferred stream overload needs readable and writable output. |
| Custom provider and context progress-callback state | Keep progress-callback storage alive until its native context or builder is freed. Provider ownership does not retain unrelated raw-pointer targets. |
| Other retained native callbacks | Keep callback targets alive until the retaining native owner is released and callback activity has finished. Do not assume the context is that owner. |

Do not operate on moved-from wrappers or keep raw native pointers past their
owner's lifetime. Use `is_valid()` only on types that expose it.

Use the operation's failure state to decide whether retry is safe:

| Operation and outcome | Ownership state | Retry action |
| --- | --- | --- |
| `ContextBuilder::create_context()` succeeds or fails | Native builder consumed | Use a new context builder for another call. |
| `Reader::with_fragment` rejects a blank format | Reader not consumed | Correct the format and reuse the reader. |
| `Reader::with_fragment` fails after native consumption | Reader consumed | Construct a new reader. |
| `Builder::with_archive` fails during native loading | Builder unusable | Construct a new builder. |
| Stream preparation fails before a consuming native call | Native handle unchanged | Correct the stream problem; the wrapper handle can be reused. |
| Context-builder validity check fails before signer registration | Signer not transferred | Signer can be reused. |
| Signer registration begins, then succeeds or fails | Signer transferred | Do not reuse or manually reclaim the signer. |

### Read an asset

- Construct `Reader` with a shared context provider. For expected unsigned input,
  use `Reader::from_asset`: a missing manifest returns an empty
  `std::optional<Reader>`; other errors propagate. Do not turn every exception
  into "unsigned."
- Ordinary input streams must be binary, seekable, and alive until reader
  destruction. A file-path reader owns its input stream.
- A reading format is a hint, not an allowlist: detected content can override it.
  Omitting the format requests content detection.
- `Reader::json()` returns the manifest store; obtaining it does not establish
  trust. Apply [validation policy](#concepts-and-validation) and follow
  [ownership](#ownership-and-lifetimes) and [error handling](#error-handling-checklist).
- See the [usage walkthrough](docs/usage.md) for reading and resource extraction.

### Configure, build, and sign

- Share a context among readers and builders with the same configuration.
  Construct them with `std::shared_ptr<IContextProvider>` and follow
  [ownership and lifetimes](#ownership-and-lifetimes).
  `Settings::set` takes serialized values: `"false"` is a boolean;
  `"\"text\""` is a string.
- Prefer one builder per output. `Builder` is an unsigned working store;
  `Signer` provides credentials or a signing callback.
- An explicit signer is borrowed for signing. Without one, the builder's context
  must have a signer.
- Use distinct source and destination paths: signing can truncate the destination.
  Give the destination a directory component, such as `output/signed.jpg`, and an
  extension matching the container.
- Signing needs an explicit output format or an output path with an extension.
  Follow [credential policy](#timestamping-trust-and-signing-credentials) and
  [error handling](#error-handling-checklist). See
  [configuration and signing overloads](docs/context-settings.md).

### Timestamping, trust, and signing credentials

- Timestamping belongs to signer configuration; verification trust belongs to the
  verifying context. Keep verification, trust, network, and timestamp policies
  explicit.
- Fixture keys are for tests only. Never put production keys in source, logs, or
  examples; use protected signing services or callback-based signers.
- Read [signer settings](docs/context-settings.md#signer-settings) and
  [trust configuration](docs/context-settings.md#trust-configuration).

### Ingredients, resources, actions, and archives

- `add_ingredient` adds source assets; choose the relationship deliberately.
  `add_resource` adds referenced binary content, not an ingredient.
- Keep actions, relationships, builder intent, and digital source type consistent
  with how the output was produced.
- `to_archive` saves working state, not a signed output asset. Load it with
  `with_archive` into a builder with an explicitly chosen context; loading
  replaces the definition rather than merging.
- Working-store archives, ingredient archives, signed manifests, and signed
  assets are different artifacts. Select the operation for the actual type.
- Prefer `Builder::sign` over manual embedding. The
  [embeddable workflow](docs/embeddable-api.md) makes the application responsible
  for placeholder placement, hashing, signing, and patching.
- Follow [archive failure and ownership rules](#ownership-and-lifetimes). See
  [working stores](docs/working-stores.md) and
  [selective manifests](docs/selective-manifests.md) before rebuilding provenance.

### Callbacks, cancellation, and threads

Shared ownership keeps objects alive; it does not synchronize access. Use separate
readers, builders, and streams for independent operations. Coordinate shared
mutable application and callback state.

For each retained callback, identify its retaining native owner and follow that
function's lifetime contract. Keep callback targets alive until that owner is
released and callback activity has finished; context lifetime alone is not a
general guarantee for callbacks retained by other native objects.

Use `ContextBuilder::with_progress_callback` and retain the context through shared
ownership. Keep callbacks short; avoid reentrant operations on participating
objects. The progress trampoline converts thrown exceptions to cancellation;
record failure details outside the callback if needed.

`Context::cancel()` supports cancellation from another thread. Keep the context
alive until both the operation and cancellation finish. Never move or destroy an
object while another thread uses it.

See [ownership and lifetimes](#ownership-and-lifetimes) and
[progress and cancellation](docs/context-settings.md#progress-callbacks-and-cancellation).

### Error-handling checklist

- Catch `c2pa::C2paException` and preserve `what()`. Also handle file and
  standard-library exceptions at the application boundary.
- Distinguish missing, invalid, unsupported, and unreadable input; never hide
  errors behind success. Only a missing manifest from `Reader::from_asset`
  becomes an empty optional.
- Inspect [validation state and diagnostics](#concepts-and-validation) before
  accepting an asset.
- After consuming-operation failures, follow the operation-specific
  [ownership rules](#ownership-and-lifetimes), rather than retrying an invalid wrapper.

### Integration checklist

- [ ] Pin the dependency, select C++17 on the application target, and link `c2pa_cpp`.
- [ ] Package both shared libraries and test the deployed executable with a signed asset.
- [ ] Keep shared contexts, caller-owned streams, and callback state alive as required.
- [ ] Configure credentials, trust, timestamps, network access, and acceptance policy.
- [ ] Exercise missing-manifest, unreadable-input, and signing-failure handling.
- [ ] Use distinct signing paths.

### Detailed usage

| Topic | Reference |
| --- | --- |
| Public declarations and ownership comments | [include/c2pa.hpp](include/c2pa.hpp) |
| Reading and resource extraction | [docs/usage.md](docs/usage.md) |
| Settings, signing overloads, trust, and cancellation | [docs/context-settings.md](docs/context-settings.md) |
| Working stores, resources, and archives | [docs/working-stores.md](docs/working-stores.md) |
| Selecting and rebuilding manifest parts | [docs/selective-manifests.md](docs/selective-manifests.md) |

## Part 2: Developing c2pa-cpp

### Repository and source of truth

Start with the [repository map](AGENTS.md#repository-map), public declarations,
matching implementation, and existing tests. Edit implementation parts and
helpers in `src/`, never generated `build/<configuration>/src/c2pa.cpp`.
Register new parts in `C2PA_CPP_PARTS` in [src/CMakeLists.txt](src/CMakeLists.txt).

### Change scope and conventions

Reuse vocabulary and helpers; avoid unrelated refactors. Do not change
`project(... VERSION ...)` or `C2PA_VERSION` without agreement that a release or
version change is in scope. Follow [contribution conventions](CONTRIBUTING.md).

### Build workflows

Run commands from the repository root. Prerequisites: C++17 compiler, CMake 3.27
or newer, Ninja, GNU Make, and network access for uncached dependencies.

- `make debug`: build in `build/debug` and export compilation commands.
- `make release`: build in `build/release`.
- Use separate build directories for different native modes or toolchains.
- For a suspected stale runtime, verify the selected dependency and actual loaded
  library. Report expected version, loaded path/version, and effects on checks;
  do not change version pins to mask a mismatch. See
  [mirror configuration](README.md#downloading-prebuilt-binaries-through-a-mirror).

### Debug with a local c2pa-rs checkout

Use only when requested; otherwise use prebuilt libraries.

1. Confirm the checkout's absolute path and revision. It must contain
   `c2pa_c_ffi/Cargo.toml` and the functions this wrapper needs. Never reset,
   switch, or update the checkout without permission. Follow its prerequisites
   and confirm `cargo --version` and `rustc --version`.
2. Replace the placeholder with that path and configure a dedicated directory:

   ```sh
   cmake -S . -B build/local-rust -G Ninja -DCMAKE_BUILD_TYPE=Debug \
     -DC2PA_BUILD_FROM_SOURCE=ON -DC2PA_RS_PATH="/absolute/path/to/c2pa-rs"
   cmake --build build/local-rust
   ctest --test-dir build/local-rust --output-on-failure
   ```

   Confirm configuration prints `Building c2pa_c from source` and the selected
   Cargo executable. This does not change the release pin.
3. After every Rust edit, preserve needed outputs, then force rebuilding and staging:

   ```sh
   cmake --build build/local-rust --target clean
   cmake --build build/local-rust
   ctest --test-dir build/local-rust --output-on-failure
   ```

   CMake does not track Rust source changes. Do not substitute `make test`: it
   deletes all of `build/` and tests a different configuration.
4. If returning to prebuilt libraries, configure a separate directory with
   `-DC2PA_BUILD_FROM_SOURCE=OFF`, then build and test that directory.

The native build invokes Cargo for `c2pa-c-ffi` in release mode, disables default
features, and enables `rust_native_crypto,file_io,http,add_thumbnails`. C++ Debug
mode does not request unoptimized Rust or Rust debug symbols. CMake stages the
native library and generated `c2pa.h` under `build/local-rust/c2pa_rust_build`;
it expects Cargo outputs in the checkout's `target/release`. Do not redirect
`CARGO_TARGET_DIR` or Cargo's output configuration without adapting the build.

Check external shared-library search-path overrides if tests load another native
library. Report checkout revision, selected build mode, and actual test results.

Dedicated-directory tests verify the selected local Rust build. If the task also
changes the C++ wrapper, they do not replace the required
[wrapper checks](#tests-and-sanitizers). Preserve needed local-build outputs before
running those destructive targets separately, and report the native mode used
for each set of results.

### Tests and sanitizers

- During development, run changed tests by name:
  `make run-single-test TEST=ContextTest.SetOverridesLastWins` (replace the name).
  Check the named result; an empty filter proves nothing.
- For an existing debug build, use `cmake --build build/debug` followed by
  `ctest --test-dir build/debug --output-on-failure` to test without cleaning.
- Before finishing C++ changes, run `make test`. For ownership, callback, or
  stream changes on supported platforms, also run `make test-san`.
- **Destructive targets:** `make test`, `make test-release`, `make test-c`,
  `make test-cpp`, `make test-san`, and `make all` delete all of `build/`.
  Preserve needed outputs and run them serially. `make test-release` is an
  additional release-configuration check.
- Sanitizers check address and undefined behavior, plus leaks where supported.
  On macOS, the Makefile prefers installed Homebrew LLVM; override with `SAN_CC`
  and `SAN_CXX`. See [startup troubleshooting](README.md#sanitizer-test-builds-fail-on-macos).
- Use existing build/workflow checks and surrounding style; do not invent a
  formatting target. Report blocked commands, failures, available results, and
  verification gaps. Startup failures and skipped checks are not passes.

### Memory handling for library writers

- Give every owned native allocation exactly one owner and use its matching
  deallocator. Borrowed handles must not be freed by the borrower.
- Protect owned results during construction and conversion so exceptions also
  release them. Reuse [native-result helpers](src/c2pa_internal.hpp) when their
  allocation contracts match; do not add manual cleanup that frees a result twice.
- Moves clear transferred handles in the source. For consuming native calls,
  clear the consumed handle even on failure and install only a returned
  replacement. Validation or stream preparation before consumption does not
  transfer ownership; follow the specific native contract.
- Free a reader's native handle before its retained stream adapters, and native
  contexts/builders before progress-callback storage.
- For other retained callbacks, preserve target storage through the retaining
  native owner's release and completion of callback activity. Document that
  owner explicitly; do not substitute a generic context-lifetime rule.
- Custom providers adopting `ContextBuilder::release()` must retain both the
  native builder and its callback owner, not only the raw handle.
- Cover partial construction, transfer, and failure paths with focused named
  tests. Run `make test` and, on supported platforms, `make test-san` for ownership
  changes. Preserve build outputs first and run destructive targets serially;
  see [tests and sanitizers](#tests-and-sanitizers).

Read [native-boundary contracts](#changing-the-native-boundary) and
[application lifetimes](#ownership-and-lifetimes) before changing resource handling.

### Changing the native boundary

Read the selected native `c2pa.h` declaration and ownership contract; verify the
pinned release supplies the function before wrapping it.

| Native contract | Implementation rule |
| --- | --- |
| Owned handle | Adopt once; free on partial construction, failure, and destruction as appropriate. |
| Borrowed handle | Keep its owner alive through the call and retained callbacks. |
| Consumed handle with replacement | After the consuming call, clear the old handle even on failure; install only the returned replacement. |
| Signer transfer | Use the existing release path; never leave two wrappers owning one signer. |
| Returned string | Reuse `detail::c_string_to_string` when its contract matches. |
| Byte buffer and signed length | Reuse `detail::to_byte_vector`; negative length fails, but null data with zero length can be valid. |
| Format-string array | Reuse `detail::c_mime_types_to_vector` and its matching array deallocator. |
| Other allocations | Match the native allocator/deallocator; never infer ownership from pointer type. |
| C++ callback from native code | Contain exceptions and return the documented failure indication. |

Use [internal helpers](src/c2pa_internal.hpp), including shared stream helpers,
without duplicating seek/read/write logic. Still check allocation failure and
exception safety. Zero is not always failure; follow each native contract and
preserve native diagnostics in `C2paException`.

Follow [memory handling for library writers](#memory-handling-for-library-writers)
for cleanup, transfers, and destruction order. Never unwind exceptions through
the C interface.

### Writing bindings for the C foreign function interface

- [ ] Inspect the selected `c2pa.h` function and existing wrappers. Confirm the pinned
  native release provides the symbol; do not infer its contract from its name.
- [ ] Match native parameter types, callback signatures, length units, and return
  conventions. Check signed lengths and narrowing conversions; distinguish text
  from binary buffers and follow the native encoding contract.
- [ ] Define the C++ declaration and its ownership/error comments in
  [include/c2pa.hpp](include/c2pa.hpp). Implement it in the matching `src/` part,
  not generated output. Context-taking entry points retain shared providers.
- [ ] Use the [native-contract table](#changing-the-native-boundary) and existing
  result/stream helpers for conversion, cleanup, and error translation. Preserve
  native diagnostics in `C2paException`; never turn native failures into success.
- [ ] Keep borrowed arguments and callback state alive for the native contract's
  required duration. Identify which native owner retains each callback and when
  callback activity ends. Callback trampolines must contain C++ exceptions and
  return the documented native failure indication. Follow
  [memory handling for library writers](#memory-handling-for-library-writers).
- [ ] Add focused success and failure tests, including relevant transfer, conversion,
  and callback edges. Run named tests and
  [required wrapper checks](#tests-and-sanitizers); finish the
  [public-feature workflow](#add-a-public-feature-end-to-end) when exposing new behavior.

### Add a public feature end to end

1. Verify availability in the pinned native release and look for existing wrappers
   and helpers.
2. Update public declarations and reference comments in
   [include/c2pa.hpp](include/c2pa.hpp), then the matching implementation part.
3. Cover ownership and failure paths using [native-boundary rules](#changing-the-native-boundary).
   Context-taking entry points must retain shared providers.
4. Add focused success/failure tests to the existing suite; run them by name.
5. Update topic documentation and affected examples.
6. Run [required checks](#tests-and-sanitizers), review compatibility effects,
   and report blockers.

#### Public feature checklist

- [ ] Native availability and helper reuse are verified.
- [ ] Declaration, implementation, ownership, and failure contracts agree.
- [ ] Named tests ran; required broader checks passed or blockers are reported.
- [ ] Related documentation and examples match the public interface.
- [ ] Compatibility effects are reviewed; no unapproved version changes.

### Documentation and examples

For documentation-only edits, check local links, heading anchors, and introduced
commands. Compile new C++ snippets against the current header and exercise them
with repository fixtures. Documentation-tool changes also require their tests.

With Doxygen installed, `make docs` builds working-tree reference documentation
at `api-docs/_build/html/index.html`. The versioned site uses published release
sources, not local interface edits. See
[documentation workflows](README.md#building-api-documentation).

### Final checklist

- [ ] Changes are in source inputs, not generated files.
- [ ] Native handles, contexts, streams, and callbacks have explicit owners.
- [ ] Failures preserve diagnostics and do not claim success.
- [ ] Task-specific checks ran; skipped or blocked checks are reported.
- [ ] Related declarations, documentation, and examples agree.
- [ ] No production credentials, unrelated refactors, or unapproved version changes.
