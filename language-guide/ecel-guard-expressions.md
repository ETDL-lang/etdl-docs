---
title: ECEL Guard Expressions
---

# ECEL — Event-tree Condition Expression Language

ECEL is ETDL's condition language for barrier branches and other boolean guards: small, typed, side-effect-free, and deterministic.

## Grammar

```
condition-expr   = "default" / comparison
comparison       = operand *WSP comparator *WSP operand
operand          = path-expr / literal
path-expr        = root-var *member-access
root-var         = "message"
member-access    = "." identifier / "[" ( "*" / index / quoted-key ) "]"
comparator       = "==" / "!=" / ">=" / "<=" / ">" / "<" / "in" / "matches"
literal          = number / string-literal / "true" / "false" / "null"
```

A condition is a **single comparison** — boolean combinators (`&&`, `||`, `!`) and function calls are not part of the grammar. String literals have no escape sequences (an embedded `"` is impossible); numbers have no exponent notation.

## Modeling compound guards: nested barriers, not `&&`/`||`

This is a deliberate design tradeoff, not a missing feature — don't spend time looking for `&&` support, it isn't coming. Restricting a condition to a single comparison is exactly what makes ECEL provably total (no recursion, no unbounded regex, always terminates) and cleanly type-checkable against an AsyncAPI schema field-by-field. A boolean-expression sublanguage would give up that guarantee.

The intended pattern for "payload valid **and** db pool available **and** circuit closed" is a **chain of barriers**, one condition per barrier, each `SUCCESS` branch flowing into the next check:

```mermaid
flowchart LR
    B1["PayloadValidBarrier<br/>message.payload.amount_cents > 0"] -->|SUCCESS| B2["DbPoolBarrier<br/>db.pool_available > 0"]
    B1 -->|FAILURE| F1["Consequence: Rejected"]
    B2 -->|SUCCESS| B3["CircuitClosedBarrier<br/>circuit.is_closed == true"]
    B2 -->|FAILURE| F2["Consequence: DbUnavailable"]
    B3 -->|SUCCESS| OK["Operation: ProcessRequest"]
    B3 -->|FAILURE| F3["Consequence: CircuitOpen"]
```

```yaml
nodes:
  PayloadValidBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "message.payload.amount_cents > 0"
        probability: 0.999
        next: DbPoolBarrier
      - outcome: FAILURE
        condition: default
        probability: 0.001
        next: RejectedConsequence
  DbPoolBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "db.pool_available > 0"
        probability: 0.995
        next: CircuitClosedBarrier
      - outcome: FAILURE
        condition: default
        probability: 0.005
        next: DbUnavailableConsequence
  CircuitClosedBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "circuit.is_closed == true"
        probability: 0.998
        next: ProcessRequestOperation
      - outcome: FAILURE
        condition: default
        probability: 0.002
        next: CircuitOpenConsequence
```

This isn't just a workaround — it's usually a *better* model than one compound condition would have been: each failure mode gets its own named branch, its own probability, and its own consequence, instead of a single "AND failed for one of three reasons" branch that loses which reason actually fired. If you only need the combined pass-through probability, it composes the same way any independent chain does: `P(all three succeed) = 0.999 × 0.995 × 0.998`.

## Operators

| Operator | Operands | Result |
|---|---|---|
| `==` / `!=` | same runtime type | bool |
| `>` `>=` `<` `<=` | both `number` | bool |
| `in` | left any, right array literal/path | bool |
| `matches` | left `string`, right regex string literal | bool |

`matches` uses an RE2-style linear-time regex engine — an invalid pattern yields `false` at runtime, never a panic.

## Wildcards

`message.payload.items[*].qty > 0` is **universal** quantification: the condition holds iff it holds for every element (empty arrays are vacuously true). This lowers to `.iter().all(...)` in generated Rust.

## Type checking

The compiler resolves each condition against the referenced AsyncAPI message schema and reports a `V-204` diagnostic on a field absent from the schema, a type mismatch, an ordering operator on a non-number, `in` on a non-array, or `matches` on a non-string.

## `default`

`default` is a parser-level sentinel, not an expression. It matches when no preceding sibling branch matched, and must be the last branch.

## Evaluation guarantees

ECEL evaluation is pure (no side effects), deterministic, and bounded — no recursion, no unbounded regex, no runtime access to environment variables, the filesystem, or the network. An oversized `[index]` saturates rather than panicking.

## Examples

```text
message.payload.items[*].qty > 0
message.payload.amount >= 10000
message.payload.status in ["PAID", "AUTHORIZED"]
message.payload.reference matches "^ORD-[0-9]{8}$"
message.headers.trace-id != null
default
```
