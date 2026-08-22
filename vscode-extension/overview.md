---
title: Features Overview
---

# VS Code Extension — Features Overview

The **ETDL — Event Tree Definition Language** extension brings syntax highlighting, live validation, IntelliSense, and IEC 62502/61025 diagram visualization to `.etdl` documents, plus an in-editor **Studio** and **Inspector** for exploring a document's structure. See [Installation](../getting-started/installation.md) to install it.

## Syntax highlighting

A TextMate grammar overlays the YAML structure with ETDL-specific scopes: node types (`barrier`, `operation`, `consequence`), fault-tree gates (`AND`, `OR`, `NOT`, `XOR`, `VOTING`, `INHIBIT`, `PRIORITY_AND`), branch outcomes, ECEL condition expressions, JSON Pointer references, retry/backoff policies, and the `x-reliability` / `x-tree-event` supplement extension fields.

## Live validation

The embedded ETDL compiler (compiled to WASM — no CLI install required) validates on open, edit, and save: syntax errors (malformed YAML, missing required sections), semantic errors (invalid probabilities, barrier branches not summing to 1.0, ECEL type errors, fault-tree gate arity, unresolved references), and non-fatal warnings. Diagnostics appear in the Problems panel, prefixed with their code (`E-103`, `V-204`, `W-402`, …). Toggle with `etdl.validation.enable`; tune debounce with `etdl.validation.debounce`.

## Event tree & fault tree visualization

**ETDL: Visualize Event Tree** renders an interactive diagram: barriers as decision diamonds with branch probabilities and ECEL conditions, operations as rectangles with retry/timeout/failure-probability annotations, consequences as terminal shapes, and fault trees with their gates and basic-event probabilities. The panel updates live as you edit. Choose the renderer (`raaml` for OMG RAAML-compliant symbols, or `mermaid`) and layout via `etdl.visualization.*` settings.

## Studio and Inspector

**ETDL: Open Studio** opens a dedicated view for a document: a graph layout of every tree in the file (via dagre), probability-conservation checks (do a barrier's branches actually sum to 1?), minimal-cut-set computation for fault trees, and connect/edit affordances for extending a tree without hand-writing YAML paths. **ETDL: Open Inspector** is the companion tree view (in the ETDL Studio activity-bar container) listing every node/gate/basic-event in the active document for quick navigation.

## Export commands

- **Export AST (JSON)** — the parsed document structure
- **Export Diagram (SVG)** — the current visualization as a standalone SVG
- **Export Markdown Report** — a readable summary of trees, probabilities, and conservation issues
- **Export Rust Evaluator** — a real compiled Rust module via the embedded compiler, without needing the CLI installed

## CLI-backed commands

A separate set of commands shells out to a real `etdl` binary (configurable via `etdl.cliPath`) rather than the bundled WASM compiler, for functionality that genuinely needs the native CLI: **Validate (CLI)**, **Analyze Reliability (CLI)**, **Show Capabilities**, **Conformance Status**, **Discover Failure Modes**, **Run Chaos Test**, and **Simulate (Monte Carlo Uncertainty)**. See [Commands & Settings Reference](commands-and-views.md) for the full list and every setting.

## IntelliSense

The extension wires the compiler's WASM semantic endpoints into native VS Code providers: go-to-definition (jump from a `next`/`onFailure`/`rootCause` reference to its node), find-references, hover, outline (event trees, fault trees, nodes, gates, basic events), completion (ETDL keywords, enum values, and known reliability source ids), and format.
