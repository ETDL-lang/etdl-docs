---
title: Writing an ETDL Document
---

# Writing an ETDL Document

An ETDL document is YAML (or JSON), with the media type `application/etdl+yaml`. See the [formal specification](https://github.com/ETDL-lang/etdl-specification/blob/main/ETDL-Specification.md) for the normative grammar; this page is a practical guide to the same structure.

## Top-level shape

```yaml
etdl: "1.0.0"                 # spec version this document conforms to
info:
  title: "..."
  version: "..."
  domain: "..."                # a logical bounded-context name, used in generated code
asyncapi_imports:
  <alias>: "./path/to/asyncapi.yaml"
eventTrees:
  <TreeId>: { ... }
faultTrees:
  <TreeId>: { ... }
supplements: [ ... ]           # optional — see Reliability Supplement
```

## References

Two kinds of reference resolve throughout a document:

- **External references** — `<alias>#/components/messages/OrderPlaced`, a JSON Pointer into an imported AsyncAPI document
- **Internal references** — a bare node/gate/basic-event id (`next: InventoryCheckBarrier`), resolved within the same document

An external reference to a schema that can't be resolved produces an `E-1xx` document/reference error; see [Diagnostic & Error Codes](../cli-reference/error-codes.md).

## Event trees

An event tree starts at an `initiatingEvent` and flows through `nodes` of three kinds:

| Node type | Meaning |
|---|---|
| `barrier` | A decision gate — branches carry an ECEL condition and a probability |
| `operation` | A side-effecting action, with `next` (success), `onFailure`, and an optional retry policy |
| `consequence` | A terminal outcome — `send` (publish a message) or `terminate` |

A barrier's branches are evaluated in document order; sibling probabilities must sum to `1.0 ± 0.0001`, and a `default` branch (matching when nothing else did) must be listed last if present. See [Event Trees & Fault Trees](event-trees-and-fault-trees.md) for the full validation rules and a worked example.

## Fault trees

A fault tree computes a top-level failure probability from `gates` (`AND`/`OR`/`NOT`/`XOR`/`VOTING`/`INHIBIT`/`PRIORITY_AND`) and `basicEvents` (leaves, given either a literal `probability` or a `failureRate` + `missionTime`). A fault tree's resolved probability can then be linked into an event tree — see [Event Trees & Fault Trees](event-trees-and-fault-trees.md#fault-tree-resolution).

## Conditions (ECEL)

Barrier branches and other boolean guards use **ECEL**, ETDL's small, typed, side-effect-free condition language — see [ECEL Guard Expressions](ecel-guard-expressions.md).

## Compiling what you write

```bash
etdl validate my-document.etdl
etdl compile my-document.etdl --target rust --out-dir ./generated
```

See [CLI Reference → Commands](../cli-reference/commands.md) for every subcommand and [Language Targets](../targets/overview.md) for the non-Rust code generation targets.
