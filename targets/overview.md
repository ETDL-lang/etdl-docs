---
title: "Java, Python, Go & .NET Targets"
---

# Language Targets

`etdl compile --target <java|python|go|dotnet>` turns one validated `.etdl` document into a developer-facing API in that language — all backed by a **single authoritative Rust implementation**, not a separate reimplementation of ETDL semantics per language.

## The model

```mermaid
flowchart TB
    S[".etdl document"] --> P["etdl-parser"]
    P --> V["etdl-compiler<br/>validate + resolve fault trees"]
    V --> RT["etdl-core<br/>the read-only, authoritative<br/>ETDL runtime (Rust)"]
    RT --> FFI["etdl-runtime-ffi<br/>stable, versioned C ABI"]
    FFI --> JB["Java binding<br/>(java.lang.foreign)"]
    FFI --> PB["Python binding<br/>(ctypes)"]
    FFI --> GB["Go binding<br/>(cgo)"]
    FFI --> NB[".NET binding<br/>(P/Invoke)"]
    JB --> JD["Java developer code"]
    PB --> PD["Python developer code"]
    GB --> GD["Go developer code"]
    NB --> ND["C# developer code"]
    V --> RG["RustCodeGenerator<br/>(--target rust, unchanged)"]
```

Branch/SLA accounting, retry backoff sequencing, and ECEL `matches`/`in` evaluation are implemented exactly once, in `etdl-core`. Every target exposes that same implementation to developers in their native language — none of them re-implement it. The `rust` target is the one exception: generated Rust code links `etdl-core` directly (no FFI needed, since it's already Rust).

## What each target generates

Every target separates a **stable/generated layer** (the runtime binding, the generated orchestration class, generated message types, and the generated handler interface's signatures — regenerated on every `etdl compile`, never hand-edited) from a **developer layer** (a hand-written class implementing the generated handler interface, and a `Publisher` wiring `consequence: send` to a real broker — never regenerated).

| Target | Binding mechanism | Repo |
|---|---|---|
| Java | Java 21+'s Foreign Function & Memory API (`java.lang.foreign`) | [`etdl-target-java`](https://github.com/ETDL-lang/etdl-target-java) |
| Python | Standard library `ctypes` — no third-party package | [`etdl-target-python`](https://github.com/ETDL-lang/etdl-target-python) |
| Go | `cgo` against the cbindgen-generated `etdl_runtime.h` | [`etdl-target-go`](https://github.com/ETDL-lang/etdl-target-go) |
| .NET | Source-generated P/Invoke (`[LibraryImport]` / `[UnmanagedCallersOnly]`) | [`etdl-target-dotnet`](https://github.com/ETDL-lang/etdl-target-dotnet) |

None of the four need their language's own toolchain *installed* to build — each is pure Rust, emitting source text (plus a manifest file like `.csproj`/`go.mod`). A JDK/Python/Go toolchain/.NET SDK is only needed to build or run the *generated* output, and only a compiled `etdl-runtime-ffi` is needed for that output to actually touch the runtime.

## Building and running

```bash
# Build the CLI with every target enabled (the default):
cargo build -p etdl-cli --release

# Generate one or several targets from one document:
etdl compile order-fulfillment.etdl --target rust,java,python,go,dotnet --out-dir ./generated

# Build the native runtime every non-Rust target's generated output needs:
cargo build -p etdl-runtime-ffi --release
# -> target/release/libetdl_runtime_ffi.{so,dylib} / etdl_runtime_ffi.dll
#    target/release/libetdl_runtime_ffi.a (static, for Go)
#    etdl-runtime-ffi/include/etdl_runtime.h
```

```bash
# Java (JDK 21+; --enable-preview only needed on JDK 21, not 22+)
javac --release 21 --enable-preview -d out $(find . -name '*.java')
java --enable-preview --enable-native-access=ALL-UNNAMED \
     -Detdl.runtime.library=/path/to/libetdl_runtime_ffi.so -cp out your.package.Main
```

```bash
# Python (3.9+, stdlib only)
ETDL_RUNTIME_LIBRARY=/path/to/libetdl_runtime_ffi.so python3 -c "import your_package.main; your_package.main.main()"
```

```bash
# Go
CGO_CFLAGS="-I/path/to/etdl-runtime-ffi/include" \
CGO_LDFLAGS="-L/path/to/target/release" \
LD_LIBRARY_PATH="/path/to/target/release" \
  go build ./...
```

```bash
# .NET (SDK 8+; generated .csproj targets net9.0 by default)
ETDL_RUNTIME_LIBRARY=/path/to/libetdl_runtime_ffi.so dotnet run
```

## Known limitation: Go

The Go target's generated `cgo` code follows well-documented idioms but, at the time of writing, has not yet been compiled against a real `go` toolchain in this project's own CI — its `go_build_*` tests skip with an explicit message rather than silently passing when no `go` toolchain is present. See the [`etdl-target-go`](https://github.com/ETDL-lang/etdl-target-go) repo for current status.

## Adding a target

A new target is a new crate (`etdl-target-<name>`) depending only on `etdl-parser`/`etdl-compiler`, implementing the `CodeGenerator` trait, and — for a native binding — binding to `etdl-runtime-ffi`'s C ABI rather than reimplementing `BranchMonitor`/`RetryPolicy`/`Condition` natively. JavaScript/TypeScript (browser via WASM, reusing [`etdl-wasm`](https://github.com/ETDL-lang/etdl); Node.js via a native addon) is the natural next target under this same architecture, not yet implemented.
