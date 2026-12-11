# Agent guidelines

Before working with or on c2pa-cpp, read the applicable sections of
[AI_WORKFLOW.md](AI_WORKFLOW.md).

- Library users: Read [Part 1: Using the library](AI_WORKFLOW.md#part-1-using-the-library)
  when writing applications, integrations, or examples.
- Library contributors: Read [Part 1](AI_WORKFLOW.md#part-1-using-the-library) and
  [Part 2: Developing c2pa-cpp](AI_WORKFLOW.md#part-2-developing-c2pa-cpp)
  before changing public behavior or native resource handling.
- Testers: Read [Part 2](AI_WORKFLOW.md#part-2-developing-c2pa-cpp) and the relevant
  [Part 1 contracts](AI_WORKFLOW.md#part-1-using-the-library). Tests that use the
  library should follow the same ownership rules as applications.
- Documentation and tooling contributors: Read
  [Part 2](AI_WORKFLOW.md#part-2-developing-c2pa-cpp) and the relevant
  [Part 1 sections](AI_WORKFLOW.md#part-1-using-the-library).
- Avoid deprecated interfaces. Construct readers and builders with
  `std::shared_ptr<IContextProvider>` to keep contexts and callbacks alive. See
  [ownership and lifetimes](AI_WORKFLOW.md#ownership-and-lifetimes).
- Use scoped destruction and existing native-result helpers.
- Edit the implementation parts in `src/`, not the generated amalgamated
  `build/<configuration>/src/c2pa.cpp`. See
  [repository and source of truth](AI_WORKFLOW.md#repository-and-source-of-truth).
- Use prebuilt native libraries unless asked to use a local c2pa-rs checkout.
  For local native debugging, confirm the checkout path and revision, then follow
  [the local-source workflow](AI_WORKFLOW.md#debug-with-a-local-c2pa-rs-checkout),
  including its rebuild steps after Rust edits.
- Run new or changed tests by name during development. Before finishing C++ code
  changes, run `make test`; also run `make test-san` on supported platforms for
  ownership, stream, or callback changes. These targets delete `build/` first:
  preserve anything needed from that directory and do not run them concurrently.
  See [tests and sanitizers](AI_WORKFLOW.md#tests-and-sanitizers).
- For documentation-only changes, check local links and compile and exercise any
  new C++ examples. Run documentation-tool tests when changing those tools. See
  [documentation and examples](AI_WORKFLOW.md#documentation-and-examples).
- Report checks that could not run and their blockers. A skipped check is not a
  passing check.
- Do not change the wrapper or native dependency version as a routine part of a
  feature or documentation change. Ask before making release/version changes.

## Repository map

| Path | Contents |
| --- | --- |
| `include/c2pa.hpp` | Public C++ declarations, inline ownership operations, and reference comments |
| `src/c2pa_core.cpp` | Exceptions and native version reporting |
| `src/c2pa_context.cpp` | Context construction, ownership transfers, progress callbacks, and cancellation |
| `src/c2pa_settings.cpp` | Settings wrappers |
| `src/c2pa_reader.cpp` | Reading, validation output, and resource extraction |
| `src/c2pa_builder.cpp` | Manifest construction, signing, ingredients, and archives |
| `src/c2pa_signer.cpp` | Signers and signing callbacks |
| `src/c2pa_streams.cpp` | C++ stream adapters |
| `src/c2pa_internal.hpp` | Shared native-result, format, file, and stream helpers |
| `CMakeLists.txt` | Wrapper version, native dependency pin, language requirements, and build options |
| `src/CMakeLists.txt` | Native dependency selection, amalgamation, linking, and installation |
| `Makefile` | Build, test, example, sanitizer, and documentation entry points |
| `tests/` | GoogleTest suites, C integration tests, fixtures, and documentation-tool tests |
| `examples/` | Example applications, including the Emscripten example |
| `docs/` | Usage and feature documentation |
| `api-docs/` | Reference-documentation configuration and version manifest |
| `scripts/` | Build and documentation tooling |
| `.github/workflows/` | Build, test, release, and documentation automation |
