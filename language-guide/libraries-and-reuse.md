---
title: Libraries & Reuse
---

# Libraries & Reuse

If two or more `.etdl` documents need the same Basic Event — the same
platform fact, the same cited probability — ETDL already has a mechanism
for declaring it once and referencing it from every document that needs
it: **Libraries**. This page is a practical, use-case-driven guide to that
mechanism. For the exhaustive reference on the `std.*` built-in modules
specifically, see the [Standard Library reference](https://github.com/ETDL-lang/etdl/blob/main/docs/reference/standard-library.md)
in the core repo.

## The problem this solves

A microservices platform has facts that are true platform-wide, not
per-service: Postgres is single-instance, the message broker has no
dead-letter queue, retries are unbounded. Every fault tree that depends on
one of these facts needs the same Basic Event — same `id`, same cited
`probability` — and without a reuse mechanism, the only option is copying
the block into every service's document by hand. Nothing then keeps the
copies in sync: a postmortem updates one service's number and the other
four silently keep the old one.

Libraries fix this the same way `asyncapi_imports` already lets many
documents share one AsyncAPI contract: define the shared content once, in
its own file, and reference it by a qualified id from as many documents as
need it.

## Declaring a library import

```yaml
libraries:
  - name: platform
    version: "1.0"
    # required: true   # default; false = warn instead of error if unresolved
```

`libraries` is an array at the document root, independent of
`asyncapi_imports` and `supplements` — a document can declare any
combination of the three. Each entry needs a `name` and a `version`
(SemVer); `required` defaults to `true`.

## Referencing a library's contents

A library's Basic Events and Gates are referenced by a **qualified id** —
`<library-name>.<component-name>` — anywhere an ordinary basic-event or
gate id is used: a fault-tree gate's `inputs`, or a fault tree's
`rootCause`.

```yaml
faultTrees:
  PaymentGatewayFailure:
    topEvent:
      id: Top
      description: "the payment gateway cannot process a transaction"
      rootCause: G
    gates:
      G:
        type: OR
        inputs: ["platform.PostgresUnavailable", "GatewayInternalError"]
    basicEvents:
      GatewayInternalError:
        description: "an unhandled error inside the gateway's own logic"
        probability: 0.00008
```

`platform.PostgresUnavailable` is not declared anywhere in this document —
it resolves from the `platform` library and is spliced in before
validation runs. A document can always override a library-provided
definition by declaring the same qualified id itself under its own
`basicEvents`/`gates`; the local declaration wins.

## Authoring your own library

A library file is ordinary ETDL — same parser, same `components` schema —
just with a `library:` manifest instead of `info:`/`eventTrees:`/
`faultTrees:`, and no top event of its own (a library file is not itself a
Conforming Document):

```yaml
# shared/platform/lib.etdl
etdl: "1.0.0"

library:
  name: platform
  version: "1.0"
  description: >-
    Platform-wide failure facts shared by every service that depends on
    the shared Postgres instance and the shared RabbitMQ broker.

components:
  basic_events:
    PostgresUnavailable:
      description: >-
        The shared Postgres instance is unreachable. Single-instance,
        no read replica — see platform runbook PG-001.
      probability: 0.00138
    RabbitMqNoDlq:
      description: >-
        A message was dropped because the broker has no dead-letter
        queue configured for this exchange.
      probability: 0.0004
```

A library may depend on other libraries in its own manifest:

```yaml
library:
  name: platform
  version: "1.0"
  dependsOn:
    - name: std.events
      version: "1.0"
```

Resolution walks this dependency graph and splices every transitively
referenced qualified id a document actually uses. A name that reappears
while it's already being resolved is a cyclic dependency (`E-117`), never
silently ignored or infinitely recursed.

## How a name resolves

```mermaid
flowchart TD
    Q["qualified id, e.g. platform.PostgresUnavailable"] --> Std{"starts with std.*?"}
    Std -->|yes| Builtin["embedded built-in registry only\n(never a search path, never lib/ —\na hard partition, not precedence)"]
    Std -->|no| Search["each --library-path directory,\nin order: <path>/platform/lib.etdl"]
    Search -->|found| Done["spliced in as an ordinary\nBasic Event / Gate, before validation"]
    Search -->|not found| User["<document-dir>/lib/platform/lib.etdl\n(project-local 'user' library)"]
    User -->|found| Done
    User -->|not found & required| E116["E-116: required library unresolved"]
```

`std.*` (`std.events`, `std.logic`, `std.probability`) is reserved for the
built-in ETDL Standard Library, shipped inside every conforming compiler —
never looked up on a search path, even if a same-named directory happens
to exist there. Any other name — like `platform` above — is an **optional
library**: resolved from each configured search path, in order, falling
back to a document-local `lib/<name>/lib.etdl` if nothing on the search
path matches.

**Version compatibility is MAJOR-only.** A document requesting
`version: "1.0"` accepts any installed library whose major version is `1`
— mirroring exactly how `etdl:` document-version and Supplement Object
versions already work. A major-version mismatch is `E-114`.

**Boundary of this version:** a library's `components` may define Basic
Events and Gates; Barrier and Operation definitions use the same object
model and may be present in a library file, but a compiler is not
required to splice references to them yet.

## Worked example: shared platform basic events across services

Two independent services — a payment gateway and an order service — both
depend on the same Postgres instance and the same RabbitMQ broker. Instead
of each service's `.etdl` document redeclaring
`PostgresUnavailable`/`RabbitMqNoDlq` with its own (potentially drifting)
probability, both reference the same `platform` library:

```
platform-libs/
  platform/
    lib.etdl              # shown above

payment-gateway/
  api.yaml
  service.etdl

order-service/
  api.yaml
  service.etdl
```

```yaml
# payment-gateway/service.etdl
etdl: "1.0.0"
info: { title: "Payment Gateway", version: "1.0.0", domain: "PaymentsContext" }
asyncapi_imports:
  api: "./api.yaml"
libraries:
  - name: platform
    version: "1.0"
eventTrees:
  RequestHandling:
    initiatingEvent: { id: RequestReceived, message: "api#/components/messages/Request", next: Complete }
    nodes:
      Complete: { type: consequence, operation: terminate }
faultTrees:
  PaymentGatewayFailure:
    topEvent: { id: Top, description: "gateway cannot process a transaction", rootCause: G }
    gates:
      G: { type: OR, inputs: ["platform.PostgresUnavailable", "platform.RabbitMqNoDlq", "GatewayInternalError"] }
    basicEvents:
      GatewayInternalError: { description: "unhandled error in gateway logic", probability: 0.00008 }
```

```yaml
# order-service/service.etdl
etdl: "1.0.0"
info: { title: "Order Service", version: "1.0.0", domain: "OrdersContext" }
asyncapi_imports:
  api: "./api.yaml"
libraries:
  - name: platform
    version: "1.0"
eventTrees:
  RequestHandling:
    initiatingEvent: { id: RequestReceived, message: "api#/components/messages/Request", next: Complete }
    nodes:
      Complete: { type: consequence, operation: terminate }
faultTrees:
  OrderProcessingFailure:
    topEvent: { id: Top, description: "an order cannot be processed", rootCause: G }
    gates:
      G: { type: OR, inputs: ["platform.PostgresUnavailable", "OrderValidationError"] }
    basicEvents:
      OrderValidationError: { description: "order payload failed validation", probability: 0.0012 }
```

(`api.yaml` is any AsyncAPI 3.0 document defining a `Request` message —
omitted here since it's unrelated to the library mechanism itself.) Both
services point at the same shared checkout with `--library-path`:

```bash
etdl validate payment-gateway/service.etdl --library-path ./platform-libs
etdl analyze  order-service/service.etdl   --library-path ./platform-libs
```

When the next postmortem revises the Postgres unavailability rate, it's
one edit, in `platform-libs/platform/lib.etdl` — every service that
references `platform.PostgresUnavailable` picks up the new number the next
time it's validated or analyzed. Nothing is re-typed, and nothing can
silently drift.

## Inspecting resolution

`etdl library resolve` shows exactly how each declared library resolved,
without compiling the document — useful for confirming a `--library-path`
setup actually reaches the file you expect before running a full analysis:

```bash
etdl library resolve payment-gateway/service.etdl --library-path ./platform-libs
etdl library list          # built-in std.* modules shipped in this binary
```

See the [CLI Commands](../cli-reference/commands.md#etdl-library-listresolve-file)
reference for the full flag list.
