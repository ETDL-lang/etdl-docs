---
title: Event Trees & Fault Trees
---

# Event Trees & Fault Trees

ETDL unifies two established reliability-engineering formalisms — **event trees** (IEC 62502) for causal sequences and **fault trees** (IEC 61025) for failure probability — resolved against AsyncAPI 3.0 message contracts.

## Event trees

An event tree starts at an `initiatingEvent` and flows through `nodes`. A path is a sequence from the initiating event to a `consequence`.

### Branch semantics

- A barrier's branches are evaluated **in document order**.
- The `default` branch matches only when no preceding sibling matched, and must be last.
- Every branch declares a probability (or `probabilitySource`); sibling probabilities must sum to `1.0 ± 0.0001`.

### Worked example

```
OrderFulfillment:
  initiatingEvent.next: InventoryCheckBarrier
  InventoryCheckBarrier (barrier):
    SUCCESS 0.95  condition: message.payload.items[*].qty > 0  → ProcessPaymentOperation
    FAILURE 0.05  condition: default                          → OutOfStockConsequence
  ProcessPaymentOperation (operation):
    next → FulfillmentConsequence
    onFailure → PaymentFailedConsequence
    retryPolicy: {maxAttempts: 3, backoffMs: 250, exponential}
    timeoutMs: 5000
```

```mermaid
flowchart TD
    IE["OrderPlacedTrigger<br/>(initiating event)"] --> B["InventoryCheckBarrier"]
    B -->|"SUCCESS 0.95<br/>items[*].qty > 0"| OP["ProcessPaymentOperation"]
    B -->|"FAILURE 0.05<br/>default"| C1["OutOfStockConsequence"]
    OP -->|"next"| C2["FulfillmentConsequence"]
    OP -->|"onFailure"| C3["PaymentFailedConsequence"]
```

Branch probabilities 0.95 + 0.05 = 1.0 ✓.

### Retry and timeout

An `operation`'s retry policy runs the handler up to `maxAttempts` times, each under a per-attempt timeout. The first success returns immediately; `fixed` backoff waits a constant `backoffMs` between attempts, `exponential` waits `backoffMs · 2^attempt`. If every attempt fails, the last error is returned; if every attempt times out with no captured error, the runtime returns a `WorkflowError` rather than panicking. Defaults: `maxAttempts: 1`, `backoffMs: 0`, strategy `fixed`, `timeoutMs: 5000`.

### What the compiler generates

Per event tree, generated Rust code emits `pub async fn handle_<snake_case(id)>(message, publisher) -> Result<(), WorkflowError>`, creates a `BranchMonitor` per reached barrier, records the taken branch and its probability, runs operations via the retry policy, and publishes consequence messages through a `Publisher` trait implementation you supply. Non-Rust targets generate the same shape through thin bindings — see [Language Targets](../targets/overview.md).

## Fault trees

A fault tree has a `topEvent` (its `rootCause` names the gate or basic event whose probability equals the top event's), named `gates`, and named `basicEvents` (leaves). Gate and basic-event ids share one namespace.

### Resolution algorithm

1. Compute each basic event's probability — either a literal `probability`, or `1 − e^(−λt)` from `failureRate` (λ) and `missionTime` (t).
2. Topologically sort gates by dependency (deterministic, sorted by gate id).
3. Evaluate gates bottom-up.
4. The top event's `rootCause` resolves to the tree's probability.

### Worked example — OR gate

```
PaymentGatewayFailure:
  topEvent.rootCause: GatewayUnavailableOrRejected  (OR)
  GatewayUnreachable: p = 0.008
  ChargeRejected:     λ = 0.00021, t = 24 → 1 − e^(−0.00021·24) ≈ 0.005027

P = 1 − (1 − 0.008)(1 − 0.005027) ≈ 0.012987
```

```mermaid
flowchart TB
    TOP["PaymentGatewayFailure<br/>P ≈ 0.012987"] --> OR["GatewayUnavailableOrRejected (OR)"]
    OR --> BE1["GatewayUnreachable<br/>p = 0.008"]
    OR --> BE2["ChargeRejected<br/>λ = 0.00021, t = 24 → p ≈ 0.005027"]
```

The compiler emits this as a Rust constant:

```rust
// Computed from faultTrees.PaymentGatewayFailure.topEvent at build time
const PROCESS_PAYMENT_OPERATION_FAILURE_PROBABILITY: f64 = 0.012987;
```

### Worked example — VOTING 2-of-3

Three identical units, each `p = 0.1`:

```
P = C(3,2)·0.1²·0.9 + C(3,3)·0.1³ = 3·0.01·0.9 + 0.001 = 0.028
```

### Worked example — PRIORITY_AND

"A fails, then B fails" (`p_A = 0.2`, `p_B = 0.3`), under a uniform-ordering assumption:

```
P = (0.2 · 0.3) / 2! = 0.03
```

### Fault-tree resolution: linking into event trees

A barrier or operation can source its failure probability from a fault tree's resolved top event, so the two formalisms compose: the fault tree computes *how likely* a failure is, and the event tree describes *what happens* along each branch.

### Minimal cut sets (MOCUS)

For coherent trees (`AND`/`OR`/`VOTING`/`INHIBIT`/`PRIORITY_AND` — `NOT`/`XOR` produce an error, since a non-coherent tree has no classical minimal cut sets), the compiler can enumerate minimal cut sets: OR gates branch into one row per input, AND/INHIBIT/PRIORITY_AND conjoin their inputs into one row, VOTING k-of-n expands to one row per size-k combination, and rows are then minimized. Independence is assumed throughout — common-cause dependence must be modeled explicitly, and `etdl analyze --dependencies` (see [CLI Reference](../cli-reference/commands.md)) is the tool for that.

## Diagnostic codes

See [Diagnostic & Error Codes](../cli-reference/error-codes.md) for the full registry (`E-1xx` document/reference errors, `V-1xx`/`V-2xx` event-tree structural/branch rules, `V-4xx`/`V-5xx` fault-tree rules, `W-4xx` warnings).
