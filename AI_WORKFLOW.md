# Assistant workflow for c2pa-cpp

The C++ wrapper calls the native C interface supplied by c2pa-rs. Use this guide
for application integration and repository changes; check current declarations,
implementations, and tests before relying on behavior.

- Applications and integrations: read Part 1.
- Library behavior or native ownership changes: read both parts.
- Documentation, tests, and tooling: read Part 2 and the relevant Part 1 contracts.

## Part 1: Using the library

### Integrate and deploy

- Require C++17 and CMake 3.27 or newer. Follow the
  [integration example](README.md#using-c2pa_cpp), pin `GIT_TAG` to a selected
  release or commit, link `c2pa_cpp`, and include `c2pa.hpp`.
- Set C++17 on the application target, for example with
  `target_compile_features(myapp PRIVATE cxx_std_17)`; the dependency does not
  select the parent project's language standard.
- Wrapper and native `c2pa_c` versions are separate; both are specified in
  [CMakeLists.txt](CMakeLists.txt). Use the pinned prebuilt native library unless
  asked to build local Rust sources.
- Deploy both shared libraries. Linking successfully does not prove runtime
  library discovery works; test the deployed executable with a signed asset.
  Repository test-library copying is not an installer. Check
  [deployment notes](ci-cd/amalgam-build.md) against current CMake targets.
- Run `make examples` from the repository root for complete
  [example applications](examples/).

### Reading, validation, and errors

- A manifest describes provenance and a signature. A manifest store contains
  manifests; `active_manifest` identifies the active one, not necessarily an
  ingredient's manifest.
- Reading without an exception does not establish trust. Inspect
  `validation_state` and diagnostics, then apply an explicit acceptance policy.
  `Valid` is not `Trusted`; configured trust anchors affect the result. Never
  disable verification or trust checks to make production input acceptable.
- For expected unsigned input, use `Reader::from_asset`: a missing manifest
  returns an empty `std::optional<Reader>`; other errors propagate. Do not turn
  every exception into "unsigned."
- Ordinary input streams must be binary, seekable, and alive until reader
  destruction. A file-path reader owns its input stream.
- A reading format is a hint, not an allowlist: detected content can override it.
  Omitting the format requests content detection. Signing needs an explicit
  output format or an output path with an extension.
- Catch `c2pa::C2paException` and preserve `what()`. Also handle file and
  standard-library exceptions at the application boundary. Distinguish missing,
  invalid, unsupported, and unreadable input; never hide errors behind success.

### Ownership and lifetimes

Use local variables and smart pointers for scoped cleanup. Wrapper destructors
free native resources; do not manually free wrapper-owned handles.

| Object or operation | Contract |
| --- | --- |
| `Reader` and `Builder` context | Use `std::shared_ptr<IContextProvider>`, not deprecated interfaces. The wrapper retains the provider and its callbacks. |
| `Settings` passed to context construction | Borrowed by reference. Later edits do not reconfigure existing contexts; create a new context. |
| Signer moved into a context | Treat it as transferred once registration begins, even if registration fails. A builder validity check before registration leaves it unchanged. |
| Explicit `Signer&` in `Builder::sign` | Borrowed for the call, not transferred. |
| Caller-owned reader stream | Declare it before the reader so the reader dies first. Shared context ownership does not keep the stream alive. |
| Synchronous signing streams | Keep them alive for the call. The preferred stream overload needs readable and writable output. |
| Custom provider and callback state | Keep callback storage alive until native context destruction. Provider ownership does not retain unrelated raw-pointer targets. |

Do not operate on moved-from wrappers or keep raw native pointers past their
owner's lifetime. Use `is_valid()` only on types that expose it.

- `ContextBuilder::create_context()` consumes the native builder on success or
  failure; use a new context builder afterward.
- `Reader::with_fragment` rejects a blank format without consuming the reader.
  A native failure after consumption requires a new reader.
- A native failure in `Builder::with_archive` leaves the builder unusable; use a
  new builder. Stream preparation errors before a consuming call leave the
  native handle unchanged.

### Configuration and signing

- Share a context among readers and builders with the same configuration.
  `Settings::set` takes serialized values: `"false"` is a boolean;
  `"\"text\""` is a string.
- Prefer one builder per output. `Builder` is an unsigned working store;
  `Signer` provides credentials or a signing callback.
- An explicit signer is borrowed for signing. Without one, the builder's context
  must have a signer.
- Use distinct source and destination paths: signing can truncate the destination.
  Give the destination a directory component, such as `output/signed.jpg`, and an
  extension matching the container.
- Timestamping belongs to signer configuration; verification trust belongs to the
  verifying context. Keep verification, trust, network, and timestamp policies
  explicit.
- Fixture keys are for tests only. Never put production keys in source, logs, or
  examples; use protected signing services or callback-based signers.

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

### Callbacks, cancellation, and threads

Shared ownership keeps objects alive; it does not synchronize access. Use separate
readers, builders, and streams for independent operations. Coordinate shared
mutable application and callback state.

Use `ContextBuilder::with_progress_callback` and retain the context through shared
ownership. Keep callbacks short; avoid reentrant operations on participating
objects. The progress trampoline converts thrown exceptions to cancellation;
record failure details outside the callback if needed.

`Context::cancel()` supports cancellation from another thread. Keep the context
alive until both the operation and cancellation finish. Never move or destroy an
object while another thread uses it.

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
4. Return to prebuilt mode in a separate directory with
   `-DC2PA_BUILD_FROM_SOURCE=OFF`, then build and test that directory.

The native build invokes Cargo for `c2pa-c-ffi` in release mode, disables default
features, and enables `rust_native_crypto,file_io,http,add_thumbnails`. C++ Debug
mode does not request unoptimized Rust or Rust debug symbols. CMake stages the
native library and generated `c2pa.h` under `build/local-rust/c2pa_rust_build`;
it expects Cargo outputs in the checkout's `target/release`. Do not redirect
`CARGO_TARGET_DIR` or Cargo's output configuration without adapting the build.

Check external shared-library search-path overrides if tests load another native
library. Report checkout revision, selected build mode, and actual test results.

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

Ownership changes must preserve these invariants:

- Free native handles exactly once, including partial-construction failures.
- Clear transferred handles in moved-from objects.
- Free a reader's native handle before its retained stream adapters.
- Free native contexts/builders before progress-callback storage.
- Custom providers adopting `ContextBuilder::release()` must retain both the
  native builder and its callback owner, not only the raw handle.
- Never unwind exceptions through the C interface.

### Public features

Verify native availability and existing helpers; then update the public
declaration/reference comments, matching implementation, focused success/failure
tests, topic documentation, and affected examples. Context-taking entry points
must retain shared providers. Run named tests and required broader checks; review
compatibility and deprecation effects. Report blockers rather than claiming success.

### Documentation and examples

For documentation-only edits, check local links, heading anchors, and introduced
commands. Compile new C++ snippets against the current header and exercise them
with repository fixtures. Documentation-tool changes also require their tests.

With Doxygen installed, `make docs` builds working-tree reference documentation
at `api-docs/_build/html/index.html`. The versioned site uses published release
sources, not local interface edits. See
[documentation workflows](README.md#building-api-documentation).
