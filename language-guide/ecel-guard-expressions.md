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

## Operands

A comparison has exactly two operands, and each one is either a **literal** (`42`, `"PAID"`, `true`, `null`, `["A","B"]`) or a **path expression** — and a path expression has exactly one possible root: the literal keyword `message`. That's not a placeholder name you're expected to substitute — `message` is the only root variable ECEL's grammar allows (see `root-var = "message"` above), enforced by the parser itself. A condition like `db.pool_available > 0` or `circuit.is_closed == true` is not valid ECEL; it fails to parse (`failed to parse condition expression`), not because those aren't good things to check, but because ECEL has no concept of "ambient system state" at all — it can only inspect the message flowing through the event tree at that point. More on that below.

### What `message` actually is

`message` is bound once per event tree, to whatever the tree's `eventTrees.<Tree>.initiatingEvent.message` reference resolves to — an AsyncAPI 3.0 Message object, either external (`<alias>#/components/messages/<id>`, from a document you attached via `asyncapi_imports`) or internal (`#/components/messages/<id>`, defined in this ETDL document's own `components.messages`). **Every barrier condition anywhere in that event tree checks the same message** — not something scoped to the individual barrier. Concretely, the compiler generates one Rust function per event tree, `handle_<initiating-event-id>(message: <MessageType>, ...)`, and every barrier's `if` check in that tree's generated body reads from that one `message` parameter.

An AsyncAPI Message has two parts ETDL exposes:

- **`message.payload.<field>`** — walks the payload's JSON Schema (whatever `properties` your AsyncAPI document declares for that message). This is where `.payload` comes from: it is not ETDL syntax or a fixed keyword, it's literally the AsyncAPI Message object's `payload` field, and everything after it (`.amount_cents`, `.currency`, `.items[*].qty`, ...) is exactly the property path through *your own* schema — defined in the AsyncAPI document you imported, not in ETDL or ECEL. The compiler resolves each such path against that schema and type-checks it (`V-204`) — an absent field, a type mismatch, or an ordering comparator (`>`, `<`, ...) on a non-number are all caught at compile time, before any code runs.
- **`message.headers.<field>`** — reads a transport header. Unlike `payload`, headers are **not currently schema-checked** — `V-204` only introspects `payload`, and at runtime the generated `headers` field is an untyped `Option<serde_json::Value>` blob, not a typed struct. This is a known, documented implementation gap, not part of the language design — treat header conditions as unchecked until this is closed.

So: `message.payload` is defined by your AsyncAPI contract, discovered per-document; ECEL itself defines only the *access syntax* around it (`.field`, `[index]`, `[*]`, `["quoted key"]`) and the fixed `message` root — it has no library of its own fields.

## Modeling compound guards: nested barriers, not `&&`/`||`

This is a deliberate design tradeoff, not a missing feature — don't spend time looking for `&&` support, it isn't coming. Restricting a condition to a single comparison is exactly what makes ECEL provably total (no recursion, no unbounded regex, always terminates) and cleanly type-checkable against an AsyncAPI schema field-by-field. A boolean-expression sublanguage would give up that guarantee.

The intended pattern for "amount valid **and** currency supported **and** reference well-formed" — three checks against the same message — is a **chain of barriers**, one condition per barrier, each `SUCCESS` branch flowing into the next check. (Verified against the real compiler: `etdl validate` reports 0 errors on this document.)

```mermaid
flowchart LR
    B1["AmountValidBarrier<br/>message.payload.amount_cents > 0"] -->|SUCCESS| B2["CurrencySupportedBarrier<br/>message.payload.currency in [...]"]
    B1 -->|FAILURE| F1["Consequence: Rejected"]
    B2 -->|SUCCESS| B3["ReferenceFormatBarrier<br/>message.payload.reference matches ..."]
    B2 -->|FAILURE| F2["Consequence: Rejected"]
    B3 -->|SUCCESS| OK["Operation: ProcessRequest"]
    B3 -->|FAILURE| F3["Consequence: Rejected"]
```

```yaml
nodes:
  AmountValidBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "message.payload.amount_cents > 0"
        probability: 0.999
        next: CurrencySupportedBarrier
      - outcome: FAILURE
        condition: default
        probability: 0.001
        next: RejectedConsequence
  CurrencySupportedBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "message.payload.currency in [\"USD\", \"EUR\", \"GBP\"]"
        probability: 0.98
        next: ReferenceFormatBarrier
      - outcome: FAILURE
        condition: default
        probability: 0.02
        next: RejectedConsequence
  ReferenceFormatBarrier:
    type: barrier
    branches:
      - outcome: SUCCESS
        condition: "message.payload.reference matches \"^ORD-[0-9]{8}$\""
        probability: 0.995
        next: ProcessRequestOperation
      - outcome: FAILURE
        condition: default
        probability: 0.005
        next: RejectedConsequence
```

This isn't just a workaround — it's usually a *better* model than one compound condition would have been: each failure mode gets its own named branch, its own probability, and its own consequence, instead of a single "AND failed for one of three reasons" branch that loses which reason actually fired. If you only need the combined pass-through probability, it composes the same way any independent chain does: `P(all three succeed) = 0.999 × 0.98 × 0.995`.

**Nesting barriers does not, by itself, let you check ambient system state** (a DB connection pool, a circuit breaker, an environment variable) — every barrier still only ever inspects the same `message`. If a real guard needs "is the DB pool available right now," that fact has to arrive *as part of a message* (something upstream publishes an observation your event tree consumes) or be checked in your own code around the generated handler — ECEL has no side-channel to reach out and ask.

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
