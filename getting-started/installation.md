---
title: Installation
---

# Installation

ETDL has two independent pieces you can install separately: the **CLI compiler** and the **VS Code extension**. You only need the one you're going to use — the extension embeds its own compiler (compiled to WASM) and does not require the CLI.

## The CLI (`etdl-cli`)

Requires the Rust toolchain.

```bash
cargo install etdl-cli
```

This installs a single binary named `etdl`, with `validate`, `compile`, `analyze`, `discover`, `reliability`, and `capabilities` subcommands. Check it's on your `PATH`:

```bash
etdl --version
```

By default the CLI is built with every optional feature enabled: the built-in reliability engine, failure discovery, and all four non-Rust code-generation targets (Java, Python, Go, .NET). See [Commands](../cli-reference/commands.md) for what each subcommand does, and `etdl capabilities` to check what's actually compiled into your build.

### Building non-Rust targets' generated output

Compiling with `--target java|python|go|dotnet` only emits source text — pure Rust, no other toolchain needed to *generate* it. Running the generated code does need a compiled native runtime library:

```bash
git clone https://github.com/ETDL-lang/etdl
cd etdl
cargo build -p etdl-runtime-ffi --release
```

See [Language Targets](../targets/overview.md) for how each language links against it.

## The VS Code extension

Install **ETDL — Event Tree Definition Language** from the VS Code Marketplace, or build a `.vsix` from source:

```bash
git clone https://github.com/ETDL-lang/etdl-vscode
cd etdl-vscode
npm install
npm run package
code --install-extension etdl-language-*.vsix
```

The extension bundles a WASM build of the same compiler the CLI uses (`etdl-wasm`) — no separate `etdl` binary install is required for validation, IntelliSense, or diagram rendering. The `etdl-cli`-backed commands (`ETDL: Validate (CLI)`, `Analyze Reliability (CLI)`, `Discover Failure Modes`, `Run Chaos Test`, `Simulate`) are the exception: those genuinely shell out to a real `etdl` binary, configurable via the `etdl.cliPath` setting (default: `etdl`, i.e. whatever's on `PATH`).

## Source repos

All ETDL source lives under the [`ETDL-lang`](https://github.com/ETDL-lang) GitHub organization — [`etdl`](https://github.com/ETDL-lang/etdl) (compiler/CLI/runtime), [`etdl-vscode`](https://github.com/ETDL-lang/etdl-vscode), [`etdl-specification`](https://github.com/ETDL-lang/etdl-specification), [`etdl-reliability`](https://github.com/ETDL-lang/etdl-reliability), and the four `etdl-target-*` repos. Everything is Apache-2.0.

## Next

Continue to [Quickstart](quickstart.md) to write and compile your first `.etdl` document.
