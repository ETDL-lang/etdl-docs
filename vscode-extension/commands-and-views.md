---
title: Commands & Settings Reference
---

# Commands & Settings Reference

All commands are available from the Command Palette, filtered by `resourceLangId == etdl` where they act on the active document.

## Commands

| Command | What it does |
|---|---|
| `ETDL: Validate Document` | Runs the embedded WASM compiler's validation on the active document |
| `ETDL: Visualize Event Tree` | Opens the interactive diagram panel |
| `ETDL: Debug Minimal Panel` | Minimal webview for diagnosing rendering issues |
| `ETDL: Open Studio` | Opens the Studio view (graph, conservation checks, minimal cut sets) |
| `ETDL: Open Inspector` | Opens the Inspector tree view |
| `ETDL: Check Probability Conservation` | Reports barriers whose branch probabilities don't sum to 1.0 |
| `ETDL: Export AST (JSON)` | Exports the parsed document structure |
| `ETDL: Export Diagram (SVG)` | Exports the current visualization as SVG |
| `ETDL: Export Markdown Report` | Exports a readable summary report |
| `ETDL: Insert Node Template` | Inserts a scaffold for a new barrier/operation/consequence/gate |
| `ETDL: New File` | Creates a new `.etdl` document from a template |
| `ETDL: Export Rust Evaluator` | Compiles the active document to Rust via the embedded compiler |
| `ETDL: Validate (CLI)` | Validates via the real `etdl` binary (`etdl.cliPath`) |
| `ETDL: Analyze Reliability (CLI)` | Runs `etdl analyze` |
| `ETDL: Show Capabilities` | Runs `etdl capabilities` |
| `ETDL: Conformance Status` | Reports conformance-level status for the active document |
| `ETDL: Discover Failure Modes` | Runs `etdl discover` against the workspace |
| `ETDL: Run Chaos Test` | Runs a chaos/fault-injection pass, seeded via `etdl.chaos.seed`/`etdl.chaos.scope` |
| `ETDL: Simulate (Monte Carlo Uncertainty)` | Runs `etdl analyze --monte-carlo` |

## Views

The **ETDL Studio** activity-bar container hosts the **Inspector** tree view, listing every node/gate/basic-event in the active document.

## Settings

| Setting | Default | Description |
|---|---|---|
| `etdl.validation.enable` | `true` | Enable live validation of `.etdl` documents |
| `etdl.validation.debounce` | `500` | Debounce delay (ms) before revalidating after edits |
| `etdl.visualization.renderer` | `raaml` | Diagram renderer: `raaml` (OMG RAAML-compliant symbols) or `mermaid` |
| `etdl.visualization.layoutDirection` | `auto` | Layout direction: `auto`, `LR`, or `TB` |
| `etdl.visualization.colorScheme` | `current` | Color scheme: `current`, `theme`, or `raaml` |
| `etdl.cliPath` | `etdl` | Path to the `etdl` CLI binary, used by the CLI-backed commands. Install with `cargo install etdl-cli`, or point this at its location |
| `etdl.chaos.seed` | `null` | Seed forwarded to `ETDL: Run Chaos Test` for deterministic failure injection |
| `etdl.chaos.scope` | `""` | Comma-separated node ids to inject chaos into (`*` for all; empty = all) |

## AsyncAPI imports

The validator resolves `asyncapi_imports` (JSON Pointer references into AsyncAPI 3.0 YAML/JSON files) from files in your workspace automatically — no configuration needed.
