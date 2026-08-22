---
title: Reliability Supplement
---

# Reliability Supplement

ETDL's core semantics (event trees, fault trees, ECEL) never assume where a probability comes from beyond a literal number or a resolved fault tree. The Reliability Supplement is the first of ETDL's **generic extension mechanism**'s supplements: it lets a basic event's probability be sourced from an external reliability artifact — with full provenance — instead of only a hand-typed literal.

## Where it fits

```mermaid
flowchart TB
    D["ETDL document"] --> C["Compiler"]
    C -->|"generic Extension API (EtdlExtension)"| F["any future supplement"]
    C --> R["Reliability Supplement"]
    R --> PP["Probability Provider"]
    PP -->|"literal"| RP["Resolved Probability<br/>(with provenance)"]
    PP -->|"artifact"| RP
    RP --> FT["Existing fault-tree evaluator<br/>(unchanged)"]
    FT --> CG["Code generation"]
```

The extension mechanism itself is not reliability-specific — any future supplement (safety, security, another tree-event domain, like the Generic Tree Event Supplement already used for non-reliability trees) plugs in through the same `EtdlExtension` trait, without changing ETDL core.

## Built-in vs. advanced

- **`etdl-reliability-core`** (built into `etdl-compiler`, on by default, WASM-safe) — the extension mechanism itself, the probability-provider seam, and local artifact resolution. This is what lets a `.etdl` document reference an external probability at all.
- **[`etdl-reliability`](https://github.com/ETDL-lang/etdl-reliability)** (a separate repo/crate, opt-in) — the heavier machinery built on top: statistical estimation (empirical/Wilson, Beta-Binomial Bayesian, exponential), sensitivity and uncertainty analysis, evidence/observations, and — via its sibling crates — a canonical failure ontology and source-code failure discovery.

This split keeps a plain `etdl compile` (or the VS Code extension's live validation) free of any statistics/analysis dependency, while `etdl reliability ...` and `etdl analyze` (see [CLI Reference](../cli-reference/commands.md)) opt into the full engine.

## A resolved probability's provenance

Every probability sourced from an artifact (rather than a literal) carries a **backward trace**: failure mode → ontology entry → evidence/observations → estimation method → artifact. `etdl reliability trace <file.rprob> <estimate-id>` prints exactly that chain — nothing is asserted without a way to ask "why is this number what it is."

## Estimating probabilities from observations

```bash
etdl reliability estimate observations.yaml --method beta-binomial --output gw.rprob
```

Supported methods: `empirical`, `beta-binomial` (Bayesian), and `exponential` (for failure-rate/mission-time data). See `etdl reliability resolve|validate|inspect|estimate|trace` in [CLI Reference → Commands](../cli-reference/commands.md).

## Dependency-aware and uncertainty analysis

Beyond simple resolution, `etdl analyze --dependencies deps.yaml` runs common-cause-aware analysis (rather than assuming independence), and `--monte-carlo N --uncertainty uncertainty.yaml` propagates declared uncertainty per basic event through the fault tree. Both are opt-in and explicit about their assumptions — a model declaring a dependency the analysis can't represent is refused rather than silently approximated. See [CLI Reference → Commands](../cli-reference/commands.md#etdl-analyze-file-options).
