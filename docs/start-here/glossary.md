# Glossary

Every term used on this site has an entry here: one or two plain sentences, plus a link to the concept page when that page exists. Each page still defines a term the first time it uses it. This glossary is a lookup.

## Token

A **token** is a signed piece of data that proves who you are. After login, the browser sends Alice's token on later API requests so the shop does not ask for her password again. See [Tokens and JWT](../concepts/tokens-and-jwt.md).

## JWT

A **JWT** (JSON Web Token) is the token format this project uses. It is a signed string. Services check the signature and then read claims such as Alice's user id and roles. See [Tokens and JWT](../concepts/tokens-and-jwt.md).

## Role

A **role** is a label on an account, such as `customer`, `seller`, `admin`, or `service`. A valid token is not enough for every action. Checkout requires the `customer` role. Stock reserve requires the `service` role.

## Gateway

The **gateway** is the single HTTP front door of the ecommerce project, on port 8080. The browser calls the gateway. The gateway checks the token and the rate limit, then forwards the request to the service that owns that path. See [API gateway](../concepts/api-gateway.md).

## Idempotency key

An **idempotency key** is a client-chosen name for one attempt, sent as the `Idempotency-Key` header. If the same key arrives twice, order-service returns the first order instead of creating a second one. See [Idempotency](../concepts/idempotency.md).

## Saga

A **saga** is a process that spans several services and must finish or be undone. Checkout's saga lives in order-service. It tracks whether stock was reserved, whether payment finished, and whether the process completed, compensated, or timed out. See [Saga orchestration](../concepts/saga-orchestration.md).

## Compensation

**Compensation** is the undo path of a saga. If payment fails, order-service releases the reserved stock and voucher, marks the order `FAILED`, and marks the saga `COMPENSATED`. See [Saga orchestration](../concepts/saga-orchestration.md).

## Transaction

A **transaction** is a database unit of work that commits completely or not at all. Checkout saves the order, the outbox event, the idempotency key, and the saga in one Postgres transaction.

## Outbox

The **outbox** is a table in the orders database. Order-service writes the event there in the same transaction as the order. A later publisher (Debezium locally, or a poller in tests) copies that row to Kafka. See [Transactional outbox](../concepts/transactional-outbox.md).

## Kafka topic

A **Kafka topic** is a named stream of messages. Other services subscribe to a topic and react when a new message arrives. Checkout writes `order.order.placed.v1` and, after success, `order.order.confirmed.v1`. See [Kafka basics](../concepts/kafka-basics.md).

## Event

An **event** is a recorded fact, such as "this order was placed" or "this order was confirmed". In this project an event is stored in the outbox, then published to a Kafka topic.

## Client credentials

**Client credentials** is a login grant for a program, not a person. Order-service uses it to get a machine token with the `service` role, then calls inventory, payment, shipping, and promotion. See [Client credentials](../concepts/client-credentials.md).

## SKU

A **SKU** (stock keeping unit) is the code for one sellable item, such as `DEMO-SKU-1`. Checkout in this project accepts only one SKU per order.

## Rate limit

A **rate limit** is a cap on how many requests a client may send in a short time. The gateway enforces it. Over the cap, the gateway answers `429 Too Many Requests`. See [Rate limiting](../concepts/rate-limiting.md).

## Webhook

A **webhook** is an HTTP call that one service makes to another when something finishes. Payment-service calls order-service when a payment succeeds or fails. That call uses a shared secret, not Alice's token.

## Debezium

**Debezium** watches the Postgres write-ahead log and publishes new outbox rows to Kafka. Locally it is the publisher. The in-process outbox poller is off unless tests turn it on. See [Debezium](../concepts/debezium.md).

## Service

A **service** is one small program with one job, such as catalog-service for products or cart-service for carts. The ecommerce project is a gateway plus 13 services. See [The map](../big-picture/the-map.md).

## Storefront

The **storefront** is the HTML shop in the browser, served by the gateway on port 8080. Guests see Catalog and Search. Logged-in users see more, depending on their roles.

## Guest

A **guest** is a visitor who is not logged in. A guest can browse, search, read stock, and read reviews. A guest cannot use a cart or check out.

## Customer

A **customer** is a logged-in buyer. Alice is the local customer account. Checkout and cart require the `customer` role.

## Seller

A **seller** is a logged-in account that can list products and set stock. Bob is the local seller account. The storefront shows Seller for the `seller` role.

## Admin

An **admin** is a logged-in account that can approve sellers, hide products, and read payouts. Carol is the local admin account. The storefront shows Admin for the `admin` role.

## Keycloak

**Keycloak** is the separate login program on port 8180. It owns passwords and roles. The shop services check the token Keycloak issues. They do not store Alice's password.

## HTTP

**HTTP** is the request-and-response protocol the browser and the services use. A caller sends a request and waits for the status and body. See [Synchronous vs asynchronous](../big-picture/sync-vs-async.md).

## Kafka

**Kafka** is a log of messages. A producer writes to a topic. Consumers read later. Checkout uses Kafka so email and other reactions can happen after the order is already paid. See [Kafka basics](../concepts/kafka-basics.md).

## Synchronous

A **synchronous** call waits for the answer. In this shop, HTTP calls are synchronous. Order-service waits for inventory to reserve stock before checkout continues.

## Asynchronous

An **asynchronous** message is published without waiting for listeners to finish. In this shop, Kafka messages are asynchronous. The confirmation email is sent after checkout has already returned.

## Port

A **port** is the numbered door a program listens on. The gateway uses 8080. Catalog-service uses 8083. The storefront only needs 8080.

## Postgres

**Postgres** is a relational database. Identity, order, inventory, payment, shipping, promotion, and notification each use their own Postgres database on the same local server. Review keeps purchase eligibility there too.

## MongoDB

**MongoDB** is a document database. Catalog stores products there. Review stores review documents there.

## Redis

**Redis** is an in-memory store. Carts live in Redis. Catalog also uses Redis as a short-lived cache of product reads. Recommendation lists live in Redis. The gateway uses Redis for rate-limit counters.

## OpenSearch

**OpenSearch** is the search engine. Search-service writes product documents there and answers guest searches from that index.

## In-memory

**In-memory** means the data lives only while the process is running. Recommendation-service keeps the last SKU per buyer in process memory. A restart forgets that chain. Redis is a separate in-memory process used for carts, cache, recommendations, and rate limits.

## Mailpit

**Mailpit** is a local fake mailbox. Notification-service sends confirmation email there. The web UI is [http://localhost:8025](http://localhost:8025).

## Microservice

A **microservice** is a service in a system that is split by job. In these docs, "service" is the usual word. The idea is the same: catalog does not own orders, and orders do not own stock. See [Microservices](../concepts/microservices.md).
