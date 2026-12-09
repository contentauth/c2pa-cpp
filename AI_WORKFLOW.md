# Assistant workflow for c2pa-cpp

Guidance for people and assistants using or developing the c2pa-cpp software
development kit. The C++ wrapper calls the native C interface supplied by c2pa-rs.

## Read first

- Writing an application or integration: read [Part 1](#part-1-using-the-library).
- Changing library behavior or implementation: read both parts.
- Changing only documentation, tests, or tooling: read
  [Part 2](#part-2-developing-c2pa-cpp) and the relevant Part 1 sections.

| Topic | Reference |
| --- | --- |
| Public declarations and ownership comments | [include/c2pa.hpp](include/c2pa.hpp) |
| Usage walkthrough | [docs/usage.md](docs/usage.md) |
| Contexts, settings, trust, and cancellation | [docs/context-settings.md](docs/context-settings.md) |
| Manifests, working stores, resources, and archives | [docs/working-stores.md](docs/working-stores.md) |
| Selecting and rebuilding manifest parts | [docs/selective-manifests.md](docs/selective-manifests.md) |
| Advanced control over manifest embedding | [docs/embeddable-api.md](docs/embeddable-api.md) |
| Runnable applications | [examples/](examples/) |
| Contribution process | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Part 1: Using the library

### Integrate into an application

Use C++17 or newer and CMake 3.27 or newer. The
[README integration example](README.md#using-c2pa_cpp) uses `FetchContent` and links
the `c2pa_cpp` target. Set `GIT_TAG` to the release tag or commit selected for your
application.

In your application's CMake project, add the dependency, link your executable
to `c2pa_cpp`, and select C++17 for that executable. For a target named `myapp`:

```cmake
target_compile_features(myapp PRIVATE cxx_std_17)
```

The dependency's language setting does not select the standard for your parent
project's application target. Include `c2pa.hpp` in code that uses the library.

The wrapper and native `c2pa_c` library have separate versions. The root
[CMakeLists.txt](CMakeLists.txt) specifies both; do not assume matching version
numbers. The normal build downloads the pinned native release for the platform.
Building the native dependency from local sources requires a Rust toolchain.

### Deploy an application

Deploy both the C++ shared library and the matching native library. A successful
link does not prove that the operating system can locate those libraries at
runtime. Follow the platform's shared-library deployment rules; the repository's
test-library copying is not an application installer. See
[build and integration details](ci-cd/amalgam-build.md), checking examples against
the current CMake targets when documentation and build behavior differ.

### Run the existing examples

From the c2pa-cpp repository root, build and run the existing demo and training
applications:

```sh
make examples
```

See [example sources](examples/) for complete programs. The short fragments below
show individual operations; they are not standalone applications. Include them
inside application error handling as described in the
[error-handling checklist](#error-handling-checklist).

### Concepts and validation

- A manifest describes provenance statements, ingredients, actions, and a
  signature for an asset.
- A manifest store contains manifests. Its `active_manifest` identifies the
  active manifest; an ingredient's manifest is not necessarily the active one.
- A `Builder` is an unsigned working store. An archive serializes working state;
  it is not the signed output asset.
- A resource is binary content referenced by a manifest, such as a thumbnail.
- A `Signer` supplies signing credentials or a signing callback.
- A `Context` carries configuration and may carry a signer. Trust configuration
  belongs in the context used for verification.

Reading without an exception does not mean an asset is trusted. Inspect the
manifest-store output, including `validation_state` and validation diagnostics,
and apply the application's acceptance policy. `Valid` and `Trusted` are not
interchangeable; configured trust anchors affect trust decisions. Do not disable
verification or trust checks to make production input appear acceptable. See
[trust configuration](docs/context-settings.md#trust-configuration).

### Ownership and lifetimes

Declare wrapper objects as local variables so their destructors run when the
enclosing scope ends, including when an exception leaves that scope. Use smart
pointers when ownership must extend beyond one scope. Wrapper destructors release
native resources; callers do not manually free handles obtained from wrappers.

| Object or argument | Contract |
| --- | --- |
| Shared context passed to `Reader` or `Builder` | Construct these objects with `std::shared_ptr<IContextProvider>`. The wrapper retains shared ownership, keeping the context and its callbacks alive. |
| `Settings` passed to context construction | Passed by reference, not moved away. Configure a new context when changing its configuration; do not expect later settings edits to reconfigure existing contexts. |
| `Signer` passed with `std::move` to a context | Once registration begins, treat the signer as transferred; do not reuse it after success or failure. A context-builder validity check that fails before registration leaves the signer unchanged. |
| `Signer&` passed explicitly to `Builder::sign` | Borrowed for signing, not transferred into the context. |
| Ordinary input stream passed to `Reader` | Caller-owned. Keep it open and alive until the reader is destroyed. |
| File path passed to `Reader` | The reader creates and owns its input file stream. |
| Streams passed to synchronous signing | Keep them alive for the entire call. Use a readable and writable output stream for the preferred stream overload. |
| Custom context provider and callback state | Keep callback storage alive until the native context is freed. Shared ownership of a provider does not extend the lifetime of unrelated raw pointers it contains. |

Declare caller-owned streams before readers so readers are destroyed first. A
shared context does not extend a caller-owned stream's lifetime.

Do not invoke normal operations on moved-from wrappers or retain raw native
pointers beyond their owner's lifetime. Where a type exposes `is_valid()`, use it
to check that type's state; do not assume every wrapper has that method.
`ContextBuilder::create_context()` consumes its native builder on success or
failure. Start with a new context builder after that call.

Use one builder per output as an application pattern.
Handle-replacement failures are operation-specific. `Reader::with_fragment`
rejects a blank format before consuming the reader, so that validation error
leaves it usable. If its native call fails after consuming the reader, construct
a new reader. Similarly, a native failure while loading `Builder::with_archive`
leaves the builder unusable; construct a new builder to retry. Stream preparation
errors before a consuming call leave the wrapper's native handle unchanged.

### Read an asset

Create a shared context, read a file, and obtain its manifest store:

```cpp
auto context = std::make_shared<c2pa::Context>();
c2pa::Reader reader(context, asset_path);
std::string manifest_store = reader.json();
```

Reading and obtaining output do not implement a trust-acceptance policy. See the
[usage walkthrough](docs/usage.md) for reading and resource extraction.

For applications where unsigned input is expected, use `Reader::from_asset`,
which returns an empty `std::optional<Reader>` for a missing manifest and
propagates other errors. Do not turn every reading exception into "unsigned."

For ordinary stream reading, open the stream in binary mode and keep it alive
for the reader's lifetime. It must support seeking. Supply the format when known;
the format-less overload requests content detection. A reading format is a hint:
detected content can override it, so it is not an input-format allowlist.
Signing requires an explicit output format, or an output path with an extension.

### Configure, build, and sign

Create a context for each configuration. Multiple readers and builders can share
the same `std::shared_ptr<Context>`; creating a new context for every object is
unnecessary when the configuration is the same. See
[contexts and settings](docs/context-settings.md) for configuration, signing,
trust settings, and context lifetime details.

Values passed to `Settings::set` are serialized values: `"false"` supplies a
boolean, while `"\"text\""` supplies a string.

```cpp
c2pa::Settings settings;
settings.set("builder.thumbnail.enabled", "false");
auto context = std::make_shared<c2pa::Context>(settings);
```

Given a manifest definition and an already configured `signer`, build and sign:

```cpp
c2pa::Builder builder(context, manifest_json);
builder.sign(source_path, dest_path, signer);
```

Use distinct input and output paths; signing can truncate an existing destination.
Give the destination a directory component, such as `output/signed.jpg`, and an
extension matching the intended container.

Passing a signer explicitly borrows it for the call. Omitting that argument
requires a signer configured in the builder's context. See
[signing overloads](docs/context-settings.md#buildersign-overloads).

### Timestamping, trust, and signing credentials

Configure timestamping and trust according to application policy. Timestamping
settings belong to signer configuration; trust settings belong to the context
used to verify assets. See [signer settings](docs/context-settings.md#signer-settings)
and [trust configuration](docs/context-settings.md#trust-configuration).

Repository fixture keys are for tests only. Do not embed production keys in
source, logs, or examples. Use an appropriate protected signing service or
callback-based signer.

### Ingredients, resources, actions, and archives

- Use `add_ingredient` for source assets and select the relationship deliberately:
  an edited parent and a placed component have different roles.
- Use `add_resource` for referenced binary content; a resource is not an ingredient.
- Keep actions, ingredient relationships, builder intent, and digital source type
  consistent with how the output was produced.
- Use `to_archive` to save a working builder and `with_archive` to load it into a
  builder with an explicitly chosen context. Loading an archive replaces the
  current definition; it is not an additive merge.
- Distinguish a working-store archive, an ingredient archive, a signed manifest,
  and a signed asset. Use the operation for the actual artifact type.

See [working stores and archives](docs/working-stores.md) and
[selective manifest construction](docs/selective-manifests.md) before rebuilding
or migrating existing provenance.

For applications that must control embedding themselves, see
[advanced embeddable signing](docs/embeddable-api.md). That workflow makes the
application responsible for placeholder placement, hashing, signing, and patching.
Use `Builder::sign` when the library can manage those steps.

### Callbacks, cancellation, and threads

A `std::shared_ptr` keeps an object alive while owners retain it. It does not lock
the object or prevent simultaneous calls from different threads. Sharing a
context does not make concurrent operations on one reader, builder, or stream
safe. Use separate readers, builders, and streams for independent operations, and
coordinate access to any shared mutable application or callback state.

For progress reporting, use `ContextBuilder::with_progress_callback` and retain
the resulting context through shared ownership. Keep callbacks short; avoid
reentrant library operations on objects already participating in the operation.
The progress trampoline converts thrown exceptions to cancellation, not to the
original exception at the call site. Record application-specific failures outside
the callback when their details are needed.

`Context::cancel()` supports cancellation from another thread. Keep the context
alive until the operation and cancellation activity have finished. Do not move or
destroy an object while another thread uses it. See
[progress and cancellation](docs/context-settings.md#progress-callbacks-and-cancellation).

### Error-handling checklist

- Catch `c2pa::C2paException` for wrapper/native failures and preserve `what()`.
- Account for file and standard-library exceptions at the application's boundary.
- Handle missing manifests separately from invalid, unsupported, or unreadable
  input; do not discard errors with a broad success-shaped fallback.
- Read validation diagnostics before deciding whether to accept the asset.
- Keep verification, trust, network access, and timestamp policies explicit.

### Integration checklist

- [ ] Select a release tag or commit and enable C++17 for the application target.
- [ ] Link `c2pa_cpp` and package both wrapper and matching native shared libraries.
- [ ] Verify the deployed executable starts and reads a signed asset.
- [ ] Share contexts by configuration and keep streams and callback state alive
      for their required lifetimes.
- [ ] Configure signing credentials, timestamping, trust, and network access.
- [ ] Apply an explicit acceptance policy using validation state and diagnostics.
- [ ] Check missing-manifest, unreadable-input, and signing-failure handling.
- [ ] Use distinct source and destination paths when signing.

## Part 2: Developing c2pa-cpp

### Repository and source of truth

Start with the [repository map](AGENTS.md#repository-map). Check declarations in
[include/c2pa.hpp](include/c2pa.hpp), the matching implementation part, and existing
tests before adding behavior.

The CMake build generates a complete amalgamated `c2pa.cpp` from the implementation
parts and internal helpers. Edit those inputs, not generated output. If adding a
new implementation part, update `C2PA_CPP_PARTS` in
[src/CMakeLists.txt](src/CMakeLists.txt).

### Change scope and conventions

Use existing vocabulary and helpers. Do not introduce automatic version bumps
or unrelated refactors.

### Build workflows

Run commands from the repository root. Install a C++17 compiler, CMake 3.27 or
newer, Ninja, and GNU Make. The initial build needs network access to retrieve
dependencies unless they are already available.

```sh
make debug
make release
```

Outputs are under `build/debug` and `build/release`. `make debug` also exports
compilation commands for editor tooling.

Use a separate build directory when switching native dependency modes or compiler
toolchains; cached CMake configuration can otherwise retain previous selections.

Do not edit native-version pins to compensate for a stale runtime library. Confirm
the selected dependency and the library actually loaded by the process.
Report any mismatch to the user, including the expected dependency, loaded library
path and version, and how the mismatch affects the current checks.
See [local-source setup](README.md#building-using-local-sources) and
[mirror configuration](README.md#downloading-prebuilt-binaries-through-a-mirror).

#### Debug with a local c2pa-rs checkout

Use this workflow when asked to build against local Rust changes. Otherwise, keep
the default prebuilt native dependency.

1. Confirm the checkout's absolute path and the revision to debug. The checkout
   must contain `c2pa_c_ffi/Cargo.toml` and supply the native functions expected by
   this wrapper. Do not reset, switch, or update that checkout without permission.
   Install the Rust toolchain and platform prerequisites specified by that
   checkout, then confirm `cargo --version` and `rustc --version` work.
2. From the c2pa-cpp repository root, configure a dedicated build directory.
   Replace the placeholder below with the confirmed checkout path:

   ```sh
   cmake -S . -B build/local-rust -G Ninja -DCMAKE_BUILD_TYPE=Debug \
     -DC2PA_BUILD_FROM_SOURCE=ON -DC2PA_RS_PATH="/absolute/path/to/c2pa-rs"
   ```

   Confirm configuration prints `Building c2pa_c from source` and the selected
   Cargo executable. This selects the checkout without changing the native
   release pin.
3. Build and test that same directory:

   ```sh
   cmake --build build/local-rust
   ctest --test-dir build/local-rust --output-on-failure
   ```

   CMake invokes Cargo for `c2pa-c-ffi`, stages the native library and generated
   `c2pa.h` under `build/local-rust/c2pa_rust_build`, and links the wrapper against
   that library. It expects Cargo outputs under the checkout's `target/release`;
   do not redirect them through `CARGO_TARGET_DIR` or Cargo configuration without
   also adapting the build.

   The wrapper uses a Debug build, but the current native build invokes
   `cargo build --release`, with default features disabled and
   `rust_native_crypto,file_io,http,add_thumbnails` enabled. C++ Debug mode does
   not request unoptimized Rust code or Rust debug symbols.
4. After changing Rust source, force the native build and staging to run again.
   The current CMake custom command does not track Rust source files as inputs.
   Cleaning only this dedicated build's outputs makes the next build invoke
   Cargo again; Cargo can reuse its own compilation cache:

   ```sh
   cmake --build build/local-rust --target clean
   cmake --build build/local-rust
   ctest --test-dir build/local-rust --output-on-failure
   ```

   Preserve any needed outputs first. Do not substitute `make test`: it deletes
   all of `build/` and uses a different build directory. Check for external
   shared-library search-path overrides if a test appears to load another native
   library.
5. To return to prebuilt libraries, use a separate build directory and explicitly
   select that mode:

   ```sh
   cmake -S . -B build/prebuilt -G Ninja -DCMAKE_BUILD_TYPE=Debug \
     -DC2PA_BUILD_FROM_SOURCE=OFF
   cmake --build build/prebuilt
   ctest --test-dir build/prebuilt --output-on-failure
   ```

Report the native checkout revision, selected build mode, and actual test results
when handing off a local-source debugging session.

### Tests and sanitizers

During iteration, build incrementally and select the affected GoogleTest case:

```sh
make run-single-test TEST=ContextTest.SetOverridesLastWins
```

Replace the example with the affected case. Read its named result and confirm it
ran; an empty filter is not evidence. Tests live in matching `*.test.cpp` files,
with shared fixtures under [tests/](tests/). Add a few behavioral cases, including
failure/ownership edges where relevant.

For an existing debug build, run its registered tests without cleaning:

```sh
cmake --build build/debug
ctest --test-dir build/debug --output-on-failure
```

Before finishing C++ code changes:

```sh
make test
```

For ownership, callback, and stream changes on supported platforms, also run:

```sh
make test-san
```

`make test`, `make test-release`, `make test-c`, `make test-cpp`, and
`make test-san` delete the entire `build/` directory before rebuilding. Preserve
needed artifacts first, and run these targets serially. `make all` also cleans.
For an additional release-configuration check, use `make test-release`.

The sanitizer target enables address and undefined-behavior checks, plus leak
checking where supported. On macOS, the Makefile selects an installed Homebrew
LLVM compiler when available; `SAN_CC` and `SAN_CXX` override that choice. Follow
[sanitizer troubleshooting](README.md#sanitizer-test-builds-fail-on-macos) for
runtime startup failures. Do not report a startup failure as a passing test run.

Follow current build and workflow checks rather than inventing a formatting
target. Preserve the surrounding style. For blocked checks, report the command,
failure, available results, and remaining verification gap.

### Changing the native boundary

Before wrapping a native function, inspect its declaration and ownership contract
in the selected native `c2pa.h`. Confirm that the pinned release supplies it.

| Native operation | C++ implementation rule |
| --- | --- |
| Returns an owned handle | Adopt it exactly once; free it on constructor failure and in the owner's destructor. |
| Borrows a handle | Keep its owner alive throughout the native call and any retained callback use. |
| Consumes a handle and returns a replacement | Clear the old wrapper handle after the consuming call, even on failure; install only the returned replacement. |
| Transfers a signer into a context builder | Use the existing release path; never leave two wrappers owning the same native signer. |
| Returns a string | Reuse `detail::c_string_to_string` when its contract matches. |
| Returns a byte buffer and signed length | Reuse `detail::to_byte_vector`; negative length is failure, while null data with zero length can be valid. |
| Returns an array of format strings | Reuse `detail::c_mime_types_to_vector` and its matching array deallocator. |
| Accepts or returns another allocation | Match the native allocator/deallocator contract; do not guess from the pointer type. |
| Runs a C++ callback from native code | Contain exceptions at the boundary and return the callback's documented failure indication. |

See [internal helpers](src/c2pa_internal.hpp). Reusing a helper does not remove
the need to reason about allocation failures and exception safety for a new path.

Ownership changes must preserve:

- Native handles are freed once, including on partial construction and failure.
- Moves clear transferred native handles in the source.
- A reader's native handle is freed before its retained stream adapters.
- Native contexts/builders are freed before progress-callback storage.
- Custom providers adopting `ContextBuilder::release()` retain both the native
  builder and its callback owner, not just the raw handle.
- Exceptions do not unwind through the C interface.

Use the shared stream helpers rather than duplicating seek/read/write logic.
Do not equate every zero result with failure; check each native function's contract.
Preserve the native error when raising `C2paException`.

### Add a public feature end to end

1. Verify native availability against the pinned dependency.
2. Check for an existing wrapper or helper before adding another.
3. Add the public declaration and reference comments in `include/c2pa.hpp`.
4. Implement it in the matching source part, including ownership and failure paths.
5. Keep context-taking entry points consistent with the shared-provider pattern.
6. Add focused tests in the existing suite; run them by name.
7. Update the matching topic document and any affected examples.
8. Run the required build/tests and review compatibility and deprecation effects.

#### Public feature checklist

- [ ] The pinned native dependency supplies the required function.
- [ ] Existing wrappers and helpers were checked for reuse.
- [ ] Public declarations and reference comments describe the new behavior.
- [ ] Implementation covers ownership transfers, cleanup, and failure paths.
- [ ] Context-taking entry points retain a shared context provider.
- [ ] Focused tests ran by name and cover relevant success and failure cases.
- [ ] Related topic documentation and affected examples are updated.
- [ ] Required build/tests passed, or their blockers are reported.
- [ ] Compatibility and deprecation effects were reviewed.

Do not change the wrapper's `project(... VERSION ...)` or native `C2PA_VERSION`
without agreement that the task includes a version/release change. Follow
[contribution and title conventions](CONTRIBUTING.md) when preparing a contribution.

### Documentation and examples

Compile new C++ snippets against the current header and exercise them with
repository fixtures.

To build reference documentation from the working tree, install Doxygen and run:

```sh
make docs
```

Open `api-docs/_build/html/index.html`. This differs from the versioned release
site, which reads published release sources rather than local public-interface
changes. See [documentation workflows](README.md#building-api-documentation).

For documentation-only edits, check relative links, heading anchors, and any
commands or examples introduced by the change. Changes to documentation scripts
also require their corresponding tests.

### Final checklist

- [ ] Public names and examples match the current C++ declarations.
- [ ] Shared contexts, streams, callbacks, and native allocations have explicit owners.
- [ ] New error paths preserve diagnostics and do not claim success.
- [ ] Named tests ran; required broader checks passed or blockers are reported.
- [ ] Related reference comments, topic documents, and examples are consistent.
- [ ] No generated source, fixture credentials, or unrelated version changes were added.
