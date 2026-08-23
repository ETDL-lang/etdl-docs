---
title: CLI Commands
---

# CLI Commands

`etdl` is the command-line interface to the ETDL compiler. Install with `cargo install etdl-cli` — see [Installation](../getting-started/installation.md).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | validation/compile/analysis failure, or I/O error |
| 2 | usage error (unknown flag/command) |

## Global flags

`--json` (machine-readable output where supported), `--quiet` (suppress non-error output), `--verbose` (extra detail).

## `etdl validate <FILE|DIR>...`

Validate one or more documents; directories are scanned recursively for `*.etdl`.

```bash
etdl validate order-fulfillment.etdl
etdl validate --json models/
```

Exit 0 when all documents validate, 1 otherwise.

## `etdl compile <FILE> [--target <TARGET>] --out-dir <DIR>`

Compile a document to one or more target languages. `--target` defaults to `rust`, and accepts a comma-separated list (`--target rust,java`) to generate several in one invocation.

```bash
etdl compile order-fulfillment.etdl --out-dir ./generated                # rust (default)
etdl compile order-fulfillment.etdl --target java --out-dir ./generated
etdl compile order-fulfillment.etdl --target rust,java,python,go,dotnet --out-dir ./generated
```

Every non-`rust` target's *generated output* needs a built `etdl-runtime-ffi` to run: `cargo build -p etdl-runtime-ffi --release`. See [Language Targets](../targets/overview.md). An unrecognized target name fails immediately, listing every target actually available in the running binary.

## `etdl analyze <FILE> [OPTIONS]`

Print a reliability summary — event-tree count, fault-tree count, each fault tree's resolved top-event probability — without generating code.

```bash
etdl analyze order-fulfillment.etdl
etdl analyze service.etdl --dependencies deps.yaml --monte-carlo 20000 --seed 7
```

Key options: `--dependencies <FILE>` (dependency-aware analysis: common-cause handling, importance, sensitivity), `--monte-carlo <N>` + `--seed <N>` (seeded uncertainty propagation), `--uncertainty <FILE>` (per-event sampling laws — `deterministic`, `uniform`, `beta`, `normal`, `lognormal`, `normal-from-interval`), `--level <L>` (interval level, default `0.95`), `--uncertainty-ranking`, `--output <FILE>`, `--library-path <DIR>` (repeatable; see [Libraries & Reuse](../language-guide/libraries-and-reuse.md)).

Without `--dependencies`, independence is assumed and recorded as an explicit assumption in the result. A model declaring a dependency the evaluator can't represent is refused (`RA001`), never silently approximated.

**`--monte-carlo` refuses to run if nothing in scope declares uncertainty** — that combination would produce a zero-width interval, a plausible-looking number that isn't actually the answer to "how much does this vary." Declare at least one input's law with `--uncertainty`, or pass `--allow-point-estimates` to run anyway. See [Diagnostic & Error Codes](error-codes.md#analysis-refusals) and [Reliability Supplement](../language-guide/reliability-supplement.md).

## `etdl library list|resolve <FILE>`

Inspect how a document's `libraries:` declarations resolve — `std.*` names a built-in module shipped in the binary; anything else resolves against `--library-path` search directories, then `<document-dir>/lib/<name>/lib.etdl`.

```bash
etdl library list
etdl library resolve service.etdl --library-path ./shared-libs
```

`--library-path` is also accepted by `compile`, `validate`, and `analyze`. See [Libraries & Reuse](../language-guide/libraries-and-reuse.md).

## `etdl reliability compare <BEFORE> <AFTER>`

Compares two `etdl analyze --output` artifacts — top-event change, input changes, assumption/method changes, importance-rank changes. Only attributes the outcome to a single cause when exactly one input changed in exactly one way.

## `etdl capabilities`

Reports which capabilities are compiled into this binary — Core/Reliability/Failure-Discovery/Ontology status, individual analysis capabilities, and registered extensions. Unimplemented functionality (correlated parameter uncertainty, conditional probability evaluation) is always reported as unsupported, never silently unavailable.

```bash
etdl capabilities --json
```

## `etdl reliability resolve|validate|inspect|estimate|trace <FILE>`

- `resolve` — resolve external probability sources, printing each value with provenance
- `validate` — validate the document and every referenced reliability artifact
- `inspect <file.rprob>` — summarize an artifact's structure and validation issues
- `estimate <observations.yaml>` — estimate probabilities from observations (`--method empirical|beta-binomial|exponential`, `--level`, `--prior-alpha`, `--prior-beta`, `--mission-time`, `--output`)
- `trace <file.rprob> <estimate-id>` — print the backward trace: failure mode → ontology → evidence → observations → method → artifact

See [Reliability Supplement](../language-guide/reliability-supplement.md).

## `etdl discover <FILE|DIR> [OPTIONS]`

Static, deterministic, read-only failure discovery on source code, mapping candidate failure modes to the reliability ontology. Never invents probabilities — only establishes *possible* failures.

```bash
etdl discover ./service --language rust --format json --min-confidence 0.7
```

## `etdl version` / `etdl --version`

Prints the CLI version.

## Output conventions

Human diagnostics: `[ERROR] E-103 (10:17): message ...` (1-based positions). JSON diagnostics: `{ code, severity, message, line, column }` (0-based). Output is fully deterministic — same input and flags always produce identical stdout/stderr.
