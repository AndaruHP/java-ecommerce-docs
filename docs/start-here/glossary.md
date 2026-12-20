# Glossary

Every term used on this site will get an entry here: one or two plain sentences, plus a link to the concept page when that page exists. The journey page still defines each term the first time it uses it. This glossary is a lookup.

## Token

A **token** is a signed piece of data that proves who you are. After login, the browser sends Alice's token on later API requests so the shop does not ask for her password again.

## JWT

A **JWT** (JSON Web Token) is the token format this project uses. It is a signed string. Services check the signature and then read claims such as Alice's user id and roles.

## Role

A **role** is a label on an account, such as `customer`, `seller`, `admin`, or `service`. A valid token is not enough for every action. Checkout requires the `customer` role. Stock reserve requires the `service` role.

## Gateway

The **gateway** is the single HTTP front door of java-ecommerce, on port 8080. The browser calls the gateway. The gateway checks the token and the rate limit, then forwards the request to the service that owns that path.

## Idempotency key

An **idempotency key** is a client-chosen name for one attempt, sent as the `Idempotency-Key` header. If the same key arrives twice, order-service returns the first order instead of creating a second one.

## Saga

A **saga** is a process that spans several services and must finish or be undone. Checkout's saga lives in order-service. It tracks whether stock was reserved, whether payment finished, and whether the process completed, compensated, or timed out.

## Compensation

**Compensation** is the undo path of a saga. If payment fails, order-service releases the reserved stock and voucher, marks the order `FAILED`, and marks the saga `COMPENSATED`.

## Transaction

A **transaction** is a database unit of work that commits completely or not at all. Checkout saves the order, the outbox event, the idempotency key, and the saga in one Postgres transaction.

## Outbox

The **outbox** is a table in the orders database. Order-service writes the event there in the same transaction as the order. A later publisher (Debezium locally, or a poller in tests) copies that row to Kafka.

## Kafka topic

A **Kafka topic** is a named stream of messages. Other services subscribe to a topic and react when a new message arrives. Checkout writes `order.order.placed.v1` and, after success, `order.order.confirmed.v1`.

## Event

An **event** is a recorded fact, such as "this order was placed" or "this order was confirmed". In this project an event is stored in the outbox, then published to a Kafka topic.

## Client credentials

**Client credentials** is a login grant for a program, not a person. Order-service uses it to get a machine token with the `service` role, then calls inventory, payment, shipping, and promotion.

## SKU

A **SKU** (stock keeping unit) is the code for one sellable item, such as `DEMO-SKU-1`. Checkout in this project accepts only one SKU per order.

## Rate limit

A **rate limit** is a cap on how many requests a client may send in a short time. The gateway enforces it. Over the cap, the gateway answers `429 Too Many Requests`.

## Webhook

A **webhook** is an HTTP call that one service makes to another when something finishes. Payment-service calls order-service when a payment succeeds or fails. That call uses a shared secret, not Alice's token.

## Debezium

**Debezium** watches the Postgres write-ahead log and publishes new outbox rows to Kafka. Locally it is the publisher. The in-process outbox poller is off unless tests turn it on.
