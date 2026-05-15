# r-abi — Product Requirements Document

**Status:** Draft  
**Version:** 0.1  

---

## Problem Statement

Rust has no stable ABI. Sharing Rust types and behavior across language boundaries today requires hand-authoring binding layers, manually annotating types for each target toolchain, and maintaining per-target generators that each independently interpret the same source — causing drift, instability, and exponential maintenance cost as targets are added.

Existing solutions (`abi_stable`, `stabby`) stabilize the Rust-to-Rust boundary only. They do not produce runnable, idiomatic code for other languages. Binding generators (`cbindgen`, `csbindgen`, `UniFFI`, `Maturin`) are excellent point solutions but require deep knowledge of each tool, manual coordination, and produce only type stubs — not working runtime implementations of async, traits, or other high-level constructs.

---

## Product Vision

`r-abi` is a stable ABI system for Rust with first-class, idiomatic bindings to Python, C#, Swift, Objective-C, and Go — authored from a single Pydantic model definition.

The author defines types and traits once. `r-abi` generates a correct, stable Rust core, all binding crates, and language-specific runtime shims — including working implementations of async awaiters, trait protocols, and interface definitions — usable out of the box in each target language.

---

## Goals

- Single source of truth: Pydantic models with extension vocabulary
- Generated Rust core crate with stable ABI guarantees
- Generated per-target binding crates — no manual annotation
- Generated runtime shims for high-level constructs (async, traits) in each target language
- Correct by construction — if it compiles, it is valid
- CI-verifiable — schema and generated artifacts are diffable and pinnable

## Non-Goals

- Runtime performance optimization of generated code
- Support for Rust features that cannot cross a C ABI boundary (e.g. generics, lifetimes in public API)
- A general-purpose Rust code generator

---

## Authoring Layer

### Source of Truth

Pydantic v2 `BaseModel` subclasses. All fields use `XField` — a thin wrapper around Pydantic `Field` that carries the `r-abi` extension vocabulary via `json_schema_extra`.

### Extension Vocabulary

| Key | Values | Purpose |
|---|---|---|
| `x-type` | `u8`, `i8`, `u16`, `i16`, `u32`, `i32`, `u64`, `i64`, `f32`, `f64` | Exact numeric primitive — overrides JSON Schema type inference |
| `x-repr` | `C`, `packed`, `transparent` | Rust `#[repr(...)]` — required on all FFI-safe types |
| `x-ffi-safe` | `true`, `false` | Include this type in the C ABI surface |
| `x-fixed-len` | integer | Fixed-size array length |
| `x-async` | `true`, `false` | Function returns a Future — emit awaiter shims in target languages |
| `x-trait` | string (trait name) | Associate this model with a named trait definition |

### Model Registry

All models are registered in a single registry module. The emitter discovers models from the registry — not by filesystem walk.

---

## Schema Layer

### Emission

`model_json_schema()` is called per registered model. Outputs are merged into a single unified schema with a `$defs` block. A normalization pass stabilizes field ordering and ensures `x-*` extensions are present on every field that requires them.

The schema is written to `schema.json` — a checked-in, versioned artifact. It is an output, not a pipeline stage.

### Validation

A validation pass runs after emission and rejects:

- Any `integer` or `number` field missing `x-type`
- Any struct marked `x-ffi-safe: true` without `x-repr: C`
- Any `$ref` cycle
- Any keyword outside the supported subset

If validation fails, no codegen runs.

---

## Rust Layer

### Workspace Structure

```
{name}-core         ← pure Rust, no binding annotations
{name}-python       ← PyO3 + Maturin wrapper
{name}-dotnet       ← csbindgen / Interoptopus wrapper  
{name}-uniffi       ← UniFFI wrapper → Swift + Objective-C
{name}-c            ← cbindgen wrapper → .h → Go (cgo)
```

Each binding crate is generated. The core crate is the only crate with business logic. Binding crates are thin wrappers that import from core and add only what their target toolchain requires.

### Core Crate

Generated from the schema. Contains:

- Struct definitions with `#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]`
- `#[repr(C)]` on types marked `x-repr: C`
- Enum definitions
- Trait definitions
- No binding annotations of any kind

### Binding Crates

| Crate | Toolchain | Annotations added |
|---|---|---|
| `{name}-python` | Maturin / PyO3 | `#[pyclass]`, `#[pymethods]`, `#[pymodule]` |
| `{name}-dotnet` | csbindgen / Interoptopus | `#[no_mangle]`, `extern "C"` |
| `{name}-uniffi` | UniFFI | `#[uniffi::export]` |
| `{name}-c` | cbindgen | `#[no_mangle]`, `extern "C"` |

---

## Target Language Outputs

### Python

- Generated via Maturin / PyO3 — not via C ABI
- Output: native Python extension module (`.pyd` / `.so`)
- Types exposed as real Python classes with `__init__`, `__repr__`
- Async: Rust `Future` wrapped in a Python `awaitable` via PyO3 async support

### C#

- Generated via csbindgen or Interoptopus
- Output: `unsafe` P/Invoke bindings + safe wrapper layer
- Async: generated C# `awaiter` that wraps a Rust future exposed over C ABI
- Types: structs with `[StructLayout(LayoutKind.Sequential)]`

### Swift

- Generated via UniFFI
- Output: Swift package with generated `.swift` bindings
- Traits: exposed as Swift `protocol` definitions
- Async: Swift `async/await` backed by Rust future via UniFFI async support

### Objective-C

- Derived from Swift via bridging header
- Output: Objective-C compatible interface from the Swift UniFFI output

### Go

- Generated via cbindgen → `.h` → cgo
- Output: Go package with cgo bindings
- Traits: exposed as Go `interface` definitions

---

## Runtime Shims

The distinguishing capability of `r-abi`. Generated alongside type bindings — not hand-authored.

### Async / Futures

A Rust `Future` cannot cross a C ABI directly. `r-abi` generates:

- A C ABI polling interface over the Rust future (exposed from the binding crate)
- A language-specific runtime shim that drives the poll loop and integrates with the target language's async runtime:
  - C#: a proper `INotifyCompletion` awaiter
  - Swift: an `async` function wrapping the poll loop
  - Python: a PyO3 native awaitable
  - Go: a goroutine-based wrapper

### Traits

A Rust trait cannot cross a C ABI directly. `r-abi` generates:

- A vtable struct over `extern "C"` function pointers (the C ABI representation)
- A language-specific interface/protocol backed by the vtable:
  - C#: `interface` + implementing class
  - Swift: `protocol` + conforming struct
  - Python: abstract base class
  - Go: `interface`

---

## Geometry — Reference Test Case

A minimal library (`Point`, `Rect`) used to validate the full pipeline end-to-end:

- Proves `XField` and schema emission work
- Proves the Rust workspace structure generates correctly
- Proves each binding crate compiles against its target toolchain
- Proves types are usable in each target language without modification

Traits are explicitly out of scope for the geometry test case.

---

## Open Questions

1. How are trait definitions authored in Pydantic? Separate model subclass, a decorator, or a standalone `XTrait` construct?
2. Does `r-abi` own the `Cargo.toml` generation including dependency versions, or does it emit a template the user pins?
3. What is the versioning strategy for the schema artifact — semver, CalSemVer, or content hash?
4. Is the generated Rust workspace intended to be checked in and human-readable, or treated as a build artifact?
5. UniFFI proc macro vs `.udl` — which authoring mode does `r-abi` target for the UniFFI binding crate?
