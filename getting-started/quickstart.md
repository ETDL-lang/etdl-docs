---
title: "Quickstart: Your First .etdl Document"
---

# Quickstart: Your First `.etdl` Document

This walks from an empty directory to a compiled, runnable event tree, using the real CLI. See [Installation](installation.md) first if you haven't installed `etdl-cli`.

## 1. Write the document

An ETDL document has three top-level parts: `info`, `eventTrees`, and `faultTrees`, plus optional `asyncapi_imports` for resolving message schemas by reference.

```yaml
etdl: "1.0.0"
info:
  title: "Order Fulfillment"
  version: "1.0.0"
  domain: "FulfillmentContext"

asyncapi_imports:
  orders_api: "./asyncapi/orders.yaml"

eventTrees:
  OrderFulfillment:
    initiatingEvent:
      id: OrderPlacedTrigger
      message: "orders_api#/components/messages/OrderPlaced"
      next: InventoryCheckBarrier
    nodes:
      InventoryCheckBarrier:
        type: barrier
        branches:
          - outcome: SUCCESS
            condition: "message.payload.items[*].qty > 0"
            probability: 0.95
            next: FulfillmentConsequence
          - outcome: FAILURE
            condition: "default"
            probability: 0.05
            next: OutOfStockConsequence
      FulfillmentConsequence:
        type: consequence
        operation: send
        channel: "orders_api#/channels/FulfillmentChannel"
        message: "orders_api#/components/messages/OrderFulfilled"
      OutOfStockConsequence:
        type: consequence
        operation: send
        channel: "orders_api#/channels/DeadLetterChannel"
        message: "orders_api#/components/messages/InventoryFailed"
```

Save this as `order-fulfillment.etdl`. (This is a real, working example — see `etdl-cli/tests/fixtures/order-fulfillment.etdl` in the `etdl` repo.)

## 2. Validate

```bash
etdl validate order-fulfillment.etdl
```

The validator reports **E-errors** (structural problems — missing fields, malformed references), **V-errors** (semantic problems — invalid probabilities, type errors, gate cycles, undefined handlers), and **W-warnings** (suspicious but non-fatal patterns). A valid document exits `0`:

```
valid: order-fulfillment.etdl (3 diagnostics cleared)
```

## 3. Compile

```bash
etdl compile order-fulfillment.etdl --target rust --out-dir ./generated
```

```
compiled 'order-fulfillment.etdl' to './generated/order-fulfillment.rs' (0 errors, 0 warnings)
```

`--target` defaults to `rust` and accepts a comma-separated list (`--target rust,java,python,go,dotnet`) to generate several targets from one document in one invocation. See [Language Targets](../targets/overview.md).

## 4. Use the generated code

The generated Rust module imports message types from your AsyncAPI-generated crates, defines a `pub async fn` per initiating event (here, `handle_order_placed_trigger`), embeds resolved fault-tree probabilities as `const`s, and uses `etdl-core` for branch/SLA accounting, retry policies, and chaos injection.

```toml
[dependencies]
etdl-core = "0.1"
```

```rust
use orders_api::messages::OrderPlaced;

consumer.on_message::<OrderPlaced>(|msg| async move {
    handle_order_placed_trigger(msg).await?;
    Ok(())
});
```

## Next

- [Writing an ETDL Document](../language-guide/writing-etdl.md) for the full document model
- [Event Trees & Fault Trees](../language-guide/event-trees-and-fault-trees.md) for validation rules and worked examples
- [CLI Reference → Commands](../cli-reference/commands.md) for every flag
