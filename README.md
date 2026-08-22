# ETDL Documentation

User-facing documentation for the [Event Tree Definition Language (ETDL)](https://github.com/ETDL-lang/etdl) — a declarative DSL that models causal sequences as **event trees** (IEC 62502) and failure probability as **fault trees** (IEC 61025), resolved against **AsyncAPI 3.0** contracts and compiled to Rust, Java, Python, Go, or .NET.

This repo is content only (Markdown + a manifest); it's rendered live by [etdl-website](https://github.com/usamassem/etdl-website)'s docs page, and is also just readable directly on GitHub via the links below.

## Contents

- **Getting Started** — [Installation](getting-started/installation.md), [Quickstart](getting-started/quickstart.md)
- **VS Code Extension** — [Features Overview](vscode-extension/overview.md), [Commands & Settings](vscode-extension/commands-and-views.md)
- **Language Guide** — [Writing an ETDL Document](language-guide/writing-etdl.md), [Event Trees & Fault Trees](language-guide/event-trees-and-fault-trees.md), [ECEL Guard Expressions](language-guide/ecel-guard-expressions.md), [Reliability Supplement](language-guide/reliability-supplement.md)
- **CLI Reference** — [Commands](cli-reference/commands.md), [Diagnostic & Error Codes](cli-reference/error-codes.md)
- **Language Targets** — [Java, Python, Go & .NET](targets/overview.md)

## Related repos

| Repo | What it is |
|---|---|
| [`etdl`](https://github.com/ETDL-lang/etdl) | The compiler, parser, runtime, and CLI |
| [`etdl-vscode`](https://github.com/ETDL-lang/etdl-vscode) | The VS Code extension |
| [`etdl-specification`](https://github.com/ETDL-lang/etdl-specification) | The formal ETDL language specification |
| [`etdl-reliability`](https://github.com/ETDL-lang/etdl-reliability) | Advanced reliability engineering (estimation, ontology, failure discovery) |
| [`etdl-target-java`](https://github.com/ETDL-lang/etdl-target-java) / [`-python`](https://github.com/ETDL-lang/etdl-target-python) / [`-go`](https://github.com/ETDL-lang/etdl-target-go) / [`-dotnet`](https://github.com/ETDL-lang/etdl-target-dotnet) | Per-language code generation targets |

## License

Apache-2.0, matching the rest of the ETDL project.
