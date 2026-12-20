# The map

Read first: [What we are building](../start-here/what-we-are-building.md), [Microservices](../concepts/microservices.md).

This page answers one question: which program owns which job, and where does that program keep its data?

The ecommerce project has 14 Maven modules under `services/`: the gateway, plus 13 shop services. The browser talks to the gateway on port 8080. The gateway forwards each `/api/1.0` path to the service that owns it.

## Why split at all

If one program owned products, stock, carts, payments, and email, a change to search could break checkout. A crash in email could take the catalog down with it.

This shop splits those jobs. Payment can be a stand-in without rewriting the catalog. Search can use a different database from products. Email can happen after the order is already paid. A crash in one job stays closer to that job.

The cost is real. A purchase now needs several programs to be running. Checkout is an HTTP saga across those programs, not one database transaction.

## Who owns what

A **service** is one of these programs. Each one has a port on localhost. Storage is what the current code actually uses. One local Postgres server hosts a separate database for each SQL service.

| Program | Port | Owns | Keeps data in | Browser reaches it through the gateway? |
| --- | --- | --- | --- | --- |
| gateway | 8080 | Front door, HTML storefront, rate limit | Redis, for the rate-limit counters | The browser talks to this |
| catalog-service | 8083 | Products and SKUs | MongoDB, plus a Redis cache of product reads | Yes, `/api/1.0/products` |
| inventory-service | 8081 | Stock counts | Postgres database `inventory` | Yes, `/api/1.0/stock` |
| order-service | 8082 | Orders, checkout saga, outbox | Postgres database `orders` | Yes, `/api/1.0/orders` |
| identity-service | 8084 | Profiles, addresses, seller applications | Postgres database `identity` | Yes, `/api/1.0/me` and seller applications |
| cart-service | 8086 | Shopping carts | Redis | Yes, `/api/1.0/cart` |
| payment-service | 8087 | Mock charges and the payout ledger | Postgres database `payments` | No. Order-service and admin-service call it directly |
| shipping-service | 8088 | Mock shipments | Postgres database `shipping` | Yes, but the storefront does not use those screens yet |
| promotion-service | 8089 | Voucher quota, including `SAVE10` | Postgres database `promotions` | No. Order-service calls it directly |
| notification-service | 8090 | Confirmation email and a delivery log | Postgres database `notifications`, plus Mailpit for the email | Yes, the delivery log. Email itself goes to Mailpit |
| review-service | 8092 | Product reviews | MongoDB for reviews. Postgres database `reviews` for "may this person review?" | Yes, `/api/1.0/reviews` |
| search-service | 8094 | Search index | OpenSearch | Yes, `/api/1.0/search` |
| recommendation-service | 8095 | Trending, bought together, similar | Redis | Yes, `/api/1.0/recommendations` |
| admin-service | 8096 | One admin URL that calls identity, catalog, and payment | No database of its own | Yes, `/api/1.0/admin` |

Keycloak on port 8180 is not in that table. It owns login, passwords, and roles. Identity-service owns shop profile data, such as a shipping address.

Postgres, MongoDB, Redis, and OpenSearch are different kinds of stores. This shop does not put every fact in one database.

## The shopping path

The first diagram is only the path a guest or a customer uses to look and buy. Other services exist. They are in the table.

```mermaid
flowchart TD
  Browser[Browser] --> Gateway[Gateway :8080]
  Gateway --> Catalog[Catalog]
  Gateway --> Search[Search]
  Gateway --> Cart[Cart]
  Gateway --> Order[Order]
  Catalog --> Mongo[(MongoDB)]
  Search --> OpenSearch[(OpenSearch)]
  Cart --> Redis[(Redis)]
  Order --> Postgres[(Postgres)]
```

Checkout then calls more services over HTTP: inventory, payment, shipping, and sometimes promotion. Those calls are not drawn here, so the picture stays small. The [order service](../services/order.md) page names them.

## After a product or an order changes

Some work does not happen inside the browser request. Catalog-service publishes `catalog.catalog.product.changed.v1` so search-service can update OpenSearch. After a successful checkout, order-service records `order.order.confirmed.v1`. Notification, review, and recommendation listen for that.

```mermaid
flowchart LR
  Order[Order] --> Outbox[Outbox table]
  Outbox --> Debezium[Debezium]
  Debezium --> Kafka[Kafka]
  Kafka --> Notify[Notification]
  Kafka --> Review[Review]
  Kafka --> Reco[Recommendation]
```

**Kafka** is a log of messages. **Debezium** copies new outbox rows from Postgres into Kafka. [Synchronous vs asynchronous](sync-vs-async.md) slows this down.

## What the gateway does not hide

The gateway is the front door. It is not a wall around every service.

Payment-service and promotion-service have no gateway route. A customer using the storefront never calls them. Order-service does.

Shipping-service and notification-service do have gateway routes. Those services still require the `service` role, so a customer token is not enough.

Admin-service has no database. When an admin opens payouts, admin-service asks payment-service, using the admin token.

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/gateway/src/main/resources/application.yml
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- services/*/src/main/resources/application.yml
- deploy/postgres/init.sql
- deploy/debezium/orders-outbox.json
-->
