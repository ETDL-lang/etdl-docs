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
