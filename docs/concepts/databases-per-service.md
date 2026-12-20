# Databases per service

Read first: [Microservices](microservices.md), [Hexagonal architecture](hexagonal-architecture.md).

## The problem

If every service wrote to one shared database, a catalog change could lock order tables. A service could read another service's rows and skip the API. The split into programs would be cosmetic.

Different jobs also want different stores. Products are documents. Stock is a row with a version. A cart is a short-lived hash. Search wants an inverted index.

## The idea

**Databases per service** means each service owns its data. Other services ask through an API or an event. They do not open the owner's tables.

The store can differ by job. The rule is ownership, not "everyone uses Postgres".

## Role in this project

Locally, one Postgres server hosts three databases: `inventory`, `orders`, and `identity`. That is still three databases. Catalog and review use MongoDB. Cart, catalog cache, recommendations, and gateway rate limits use Redis. Search uses OpenSearch.

Some services keep data only in process memory: payment, shipping, promotion, and the notification delivery log. Review's "who bought what" log is also in memory. A restart clears those facts.

Admin-service has no database. It fans out to identity, catalog, and payment.

## How it works here

1. A service reads and writes only its own store.
2. Checkout does not update stock tables. It calls inventory over HTTP.
3. Search does not read MongoDB. It builds its own OpenSearch documents from catalog events.
4. Identity stores profiles. Keycloak stores passwords. Those are different owners.

```mermaid
flowchart TD
  Catalog[Catalog] --> Mongo[(MongoDB)]
  Inventory[Inventory] --> PgInv[(Postgres inventory)]
  Order[Order] --> PgOrd[(Postgres orders)]
  Cart[Cart] --> Redis[(Redis)]
  Search[Search] --> Os[(OpenSearch)]
  Payment[Payment] --> Mem[Process memory]
```

## Important code

Order-service's datasource points at the `orders` database, not at inventory:

```yaml
datasource:
  url: jdbc:postgresql://localhost:5432/orders
  username: orders
  password: orders
```

Payment's repository is a map in memory:

```java
private final ConcurrentHashMap<UUID, Payment> byId = new ConcurrentHashMap<>();
```

That is still "owned by payment-service". It is not durable.

## Trade-offs

Ownership keeps a service deployable and understandable. The cost is joins across services: the product page asks catalog, then inventory, then review. In-memory stand-ins make local runs lighter and lose data on restart.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/resources/application.yml
- services/catalog-service/src/main/resources/application.yml
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/memory/InMemoryPayments.java
- deploy/postgres/init.sql
- compose.yaml
-->
