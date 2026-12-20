# Databases per service

Read first: [Microservices](microservices.md), [Hexagonal architecture](hexagonal-architecture.md).

## The problem

If every service wrote to one shared database, a catalog change could lock order tables. A service could read another service's rows and skip the API. The split into programs would be cosmetic.

Different jobs also want different stores. Products are documents. Stock is a row with a version. A cart is a short-lived hash. Search wants an inverted index.

## The idea

**Databases per service** means each service owns its data. Other services ask through an API or an event. They do not open the owner's tables.

The store can differ by job. The rule is ownership.

## Role in this project

Locally, one Postgres server hosts a separate database for each SQL service: `inventory`, `orders`, `identity`, `payments`, `shipping`, `promotions`, `notifications`, and `reviews`. That is still one database per owner. Catalog uses MongoDB. Review uses MongoDB for review documents and Postgres for purchase eligibility. Cart, catalog cache, recommendations, and gateway rate limits use Redis. Search uses OpenSearch.

Admin-service has no database. It fans out to identity, catalog, and payment.

Flyway owns the SQL schemas. `SAVE10` is seeded once in the `promotions` database. A restart keeps payments, shipments, voucher quota, delivery logs, and who may review.

## How it works here

1. A service reads and writes only its own store.
2. Checkout does not update stock tables. It calls inventory over HTTP.
3. Search does not read MongoDB. It builds its own OpenSearch documents from catalog events.
4. Identity stores profiles. Keycloak stores passwords. Those are different owners.
5. Review-service writes a purchase row to Postgres when it consumes `order.order.confirmed.v1`, then writes the review document to MongoDB.

```mermaid
flowchart TD
  Catalog[Catalog] --> Mongo[(MongoDB)]
  Inventory[Inventory] --> PgInv[(Postgres inventory)]
  Order[Order] --> PgOrd[(Postgres orders)]
  Cart[Cart] --> Redis[(Redis)]
  Payment[Payment] --> PgPay[(Postgres payments)]
  Review[Review] --> Mongo
  Review --> PgRev[(Postgres reviews)]
```

## Important code

Payment-service's datasource points at the `payments` database:

```yaml
datasource:
  url: jdbc:postgresql://localhost:5432/payments
  username: payments
  password: payments
```

Promotion locks the voucher row while it decrements quota:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select v from VoucherEntity v where v.code = :code")
Optional<VoucherEntity> findLocked(@Param("code") String code);
```

That lock belongs to promotion-service. Order-service never opens the `promotions` tables.

## Trade-offs

Ownership keeps a service deployable and understandable. The cost is joins across services: the product page asks catalog, then inventory, then review.

The local Postgres init script runs only on an empty volume. An older volume will not create the new databases until they are created by hand or the volume is recreated.

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- deploy/postgres/init.sql
- services/payment-service/src/main/resources/application.yml
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/out/persistence/SpringDataVoucherRepository.java
- services/review-service/src/main/resources/application.yml
- services/order-service/src/main/resources/application.yml
- compose.yaml
-->
