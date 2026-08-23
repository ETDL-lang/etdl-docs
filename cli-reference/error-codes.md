---
title: Diagnostic & Error Codes
---

# Diagnostic & Error Codes

Every diagnostic the compiler emits carries a stable code, so tooling (including the VS Code extension's Problems panel) can key off it directly rather than parsing message text.

## Document & reference errors (E-1xx)

Structural problems: missing required fields, malformed references, an external reference that can't be resolved against an imported AsyncAPI document.

## Event tree rules (V-1xx)

| Code | Rule |
|---|---|
| V-101 | `next`/`onFailure`/`initiatingEvent.next` does not resolve to a node in the tree |
| V-102 | cycle among nodes |
| V-103 | a node is unreachable from the initiating event |
| V-104 | a path from the initiating event does not terminate in a consequence |

## Barrier & branch rules (V-2xx)

| Code | Rule |
|---|---|
| V-201 | a barrier has fewer than 2 branches |
| V-202 | more than one `default` branch, or `default` not evaluated last |
| V-203 | branch probabilities must be in `[0,1]` and sibling branches must sum to `1.0 ± 0.0001` |
| V-204 | an ECEL condition references a field absent from the AsyncAPI schema, or has a type mismatch |

## Operation & consequence rules (V-3xx)

| Code | Rule |
|---|---|
| V-301 | an operation's `handler` is not a valid identifier |
| V-302 | a `send` consequence omits `channel` or `message` |
| W-401 | an operation has no `onFailure` path (warning, not an error) |

## Fault tree rules (V-4xx / V-5xx)

| Code | Rule |
|---|---|
| V-401 | `rootCause` or a gate input does not resolve |
| V-402 | a gate and a basic event share an id |
| V-403 | cycle among gates |
| V-404 | a gate/basic event unreachable from `rootCause` |
| V-501 | gate arity (AND/OR ≥2, NOT =1, XOR =2, VOTING ≥2, INHIBIT =2, PRIORITY_AND ≥2) |
| V-502 | VOTING requires `1 ≤ k ≤ n` |
| V-503 | a basic event must supply both or neither of `probability`/`failureRate` |
| V-504 | `failureRate` without `missionTime` |
| V-505 | `INHIBIT` gate without `inhibitCondition` |
| V-506 | a transfer target isn't `#/faultTrees/<id>/…`, or references a missing tree |
| W-406 | a house event declares a probability/failureRate (boundary condition — warning) |

## Analysis refusals

| Code | Rule |
|---|---|
| RA001 | a model declares a conditional probability or `depends-on` edge that dependency-aware analysis can't represent — refused rather than approximated with an independence answer |
| RA013 | `--monte-carlo` requested but no basic event in scope declares uncertainty — refused (exit 1) rather than reporting a zero-width interval as a finding of certainty; opt in with `--allow-point-estimates` |

## Severity levels

- **E** (error) — structural; the document cannot be processed further
- **V** (error) — semantic/validation; the document parses but violates a rule
- **W** (warning) — non-fatal, but worth surfacing

See [Event Trees & Fault Trees](../language-guide/event-trees-and-fault-trees.md) and [ECEL Guard Expressions](../language-guide/ecel-guard-expressions.md) for the semantics behind these rules, and the [formal specification](https://github.com/ETDL-lang/etdl-specification/blob/main/ETDL-Specification.md#7-semantic-validation-rules) for the normative registry.
