# The map

Read first: [What we are building](../start-here/what-we-are-building.md), [gateway](../start-here/glossary.md#gateway).

This page answers one question: which program owns which job, and where does that program keep its data?

The repo has 14 Maven modules under `services/`: the gateway, plus 13 shop services. The browser talks to the gateway. The gateway forwards to the service that owns the path.

## Try this first

If the shop is running:

1. Open [http://localhost:8080](http://localhost:8080) as a guest.
2. Open Catalog. That page asked the gateway for products. Catalog-service answered. You did not call port 8083 yourself.
3. Open Search and type a word. Search-service answered, through the same gateway.
4. Log in as `alice` / `alice` and open Cart. Cart-service answered. A guest cannot do this.
5. If you want to see the split more clearly, open [http://localhost:8080/api/1.0/products?page=0&size=20](http://localhost:8080/api/1.0/products?page=0&size=20). You should get JSON from the gateway, not from a second website.

To use the storefront, you only need port 8080. The other ports matter when you run or debug the shop.

## Why split at all

If one program owned products, stock, carts, payments, and email, a change to search could break checkout. A crash in email could take the catalog down with it.

This shop splits those jobs. Payment can be a stand-in without rewriting the catalog. Search can use a different database from products. Email can happen after the order is already paid. A crash in one job stays closer to that job.

The cost is real. A purchase now needs several programs to be running. The [checkout journey](../journeys/alice-clicks-checkout.md) shows that cost in one click.

## Who owns what

A **service** is one of these programs. Each one has a port on localhost. Storage is what the current code actually uses. Payment, shipping, promotion, and notification keep data in memory: restart the service and that data is gone.

| Program | Port | Owns | Keeps data in | Browser reaches it through the gateway? |
| --- | --- | --- | --- | --- |
| gateway | 8080 | Front door, HTML storefront, rate limit | Redis, for the rate-limit counters | The browser talks to this |
| catalog-service | 8083 | Products and SKUs | MongoDB, plus a Redis cache of product reads | Yes, `/api/1.0/products` |
| inventory-service | 8081 | Stock counts | Postgres database `inventory` | Yes, `/api/1.0/stock` |
| order-service | 8082 | Orders, checkout saga, outbox | Postgres database `orders` | Yes, `/api/1.0/orders` |
| identity-service | 8084 | Profiles, addresses, seller applications | Postgres database `identity` | Yes, `/api/1.0/me` and seller applications |
| cart-service | 8086 | Shopping carts | Redis | Yes, `/api/1.0/cart` |
| payment-service | 8087 | Mock charges and the payout ledger | Memory | No. Order-service and admin-service call it directly |
| shipping-service | 8088 | Mock shipments | Memory | Yes, but the storefront does not use those screens yet |
| promotion-service | 8089 | Voucher quota, including `SAVE10` | Memory | No. Order-service calls it directly |
| notification-service | 8090 | Confirmation email and a delivery log | Memory, plus Mailpit for the email | Yes, the delivery log. Email itself goes to Mailpit |
| review-service | 8092 | Product reviews | MongoDB. "May this person review?" is kept in memory | Yes, `/api/1.0/reviews` |
| search-service | 8094 | Search index | OpenSearch | Yes, `/api/1.0/search` |
| recommendation-service | 8095 | Trending, bought together, similar | Redis | Yes, `/api/1.0/recommendations` |
| admin-service | 8096 | One admin URL that calls identity, catalog, and payment | No database of its own | Yes, `/api/1.0/admin` |

Keycloak on port 8180 is not in that table. It owns login, passwords, and roles. Identity-service owns shop profile data, such as a shipping address.

Postgres, MongoDB, Redis, and OpenSearch are different kinds of stores. You do not need their internals on this page. You only need to know that this shop does not put every fact in one database.

## The shopping path

The first diagram is only the path a guest or Alice uses to look and buy. Other services exist. They are in the table.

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

In that picture, **Catalog** is catalog-service, **Search** is search-service, **Cart** is cart-service, and **Order** is order-service.

Checkout then calls more services over HTTP: inventory, payment, shipping, and sometimes promotion. Those calls are not drawn here, so the picture stays small. The checkout journey draws them.

## After a product or an order changes

Some work does not happen inside the browser request. Catalog-service publishes `catalog.catalog.product.changed.v1` so search-service can update OpenSearch. After a successful checkout, order-service records `order.order.confirmed.v1`. Notification, review, and recommendation listen for that.

The second diagram is only that later path for a confirmed order.

```mermaid
flowchart LR
  Order[Order] --> Outbox[Outbox table]
  Outbox --> Debezium[Debezium]
  Debezium --> Kafka[Kafka]
  Kafka --> Notify[Notification]
  Kafka --> Review[Review]
  Kafka --> Reco[Recommendation]
```

**Kafka** is a log of messages. **Debezium** copies new outbox rows from Postgres into Kafka. The next Big picture page, [Synchronous vs asynchronous](sync-vs-async.md), slows this down.

## What the gateway does not hide

The gateway is the front door. It is not a wall around every service.

Payment-service and promotion-service have no gateway route. A customer using the storefront never calls them. Order-service does.

Shipping-service and notification-service do have gateway routes now. The services still require the `service` role, so Alice's customer token is not enough.

Admin-service has no database. When Carol opens payouts, admin-service asks payment-service, using Carol's token.

## What to remember

- The browser talks to the gateway on port 8080. The gateway forwards to the service that owns the path.
- There are 13 shop services behind the gateway. Each owns one job.
- Storage is mixed: Postgres, MongoDB, Redis, OpenSearch, and some in-memory stand-ins.
- Payment and promotion are not on the gateway. Checkout still uses them, through order-service.
- Some work waits for the HTTP response. Some work happens later, through Kafka.

## Where this was checked

- `services/gateway/src/main/resources/application.yml`
- `services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java`
- `services/catalog-service/src/main/resources/application.yml`
- `services/inventory-service/src/main/resources/application.yml`
- `services/order-service/src/main/resources/application.yml`
- `services/identity-service/src/main/resources/application.yml`
- `services/cart-service/src/main/resources/application.yml`
- `services/payment-service/src/main/resources/application.yml`
- `services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/memory/InMemoryPayments.java`
- `services/shipping-service/src/main/resources/application.yml`
- `services/shipping-service/src/main/java/com/andaru/ecommerce/shipping/adapter/out/memory/InMemoryShipments.java`
- `services/promotion-service/src/main/resources/application.yml`
- `services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/out/memory/InMemoryVouchers.java`
- `services/notification-service/src/main/resources/application.yml`
- `services/notification-service/src/main/java/com/andaru/ecommerce/notification/adapter/out/memory/InMemoryDeliveries.java`
- `services/review-service/src/main/resources/application.yml`
- `services/search-service/src/main/resources/application.yml`
- `services/recommendation-service/src/main/resources/application.yml`
- `services/admin-service/src/main/resources/application.yml`
- `services/admin-service/src/main/java/com/andaru/ecommerce/admin/application/AdminService.java`
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java`
- `services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java`
- `deploy/debezium/orders-outbox.json`
- `marketplace.http`

Verified against java-ecommerce commit `84185d1`.
