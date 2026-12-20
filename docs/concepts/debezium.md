# Change data capture with Debezium

Read first: [Transactional outbox](transactional-outbox.md), [Kafka basics](kafka-basics.md).

## The problem

The outbox solves the dual-write problem only if something reliably copies new rows to Kafka. A homemade loop can miss rows, publish twice, or die with the service. The shop still needs a publisher that notices committed writes even when order-service is busy with checkout.

## The idea

**Change data capture** means watching the database's own change log and reacting to new writes. Postgres records every committed change in the **write-ahead log**. **Debezium** is a Kafka Connect connector that reads that log.

Debezium does not ask order-service "do you have new events?" It tails the log. When an outbox row appears, Debezium publishes it.

## Role in this project

Debezium is the local publisher for the orders outbox. The in-process poller stays off unless a test turns it on.

Local Postgres starts with `wal_level=logical`. Logical replication is what lets an external reader decode row changes, not only crash-recovery records.

## How it works here

1. Checkout commits an outbox row in the `orders` database.
2. Postgres appends that insert to the write-ahead log.
3. Debezium Connect, running as its own container, reads the log through a replication slot named `orders_outbox`.
4. The connector watches only `public.outbox`. Updates and deletes are skipped. The snapshot mode is `no_data`, so it does not dump the whole table on start.
5. The outbox event router reads the row, uses the `topic` column as the Kafka topic, uses `message_key` as the Kafka key, and uses `payload` as the Kafka value.
6. `traceparent` is copied onto a Kafka header so consumers can continue the trace.

```mermaid
flowchart LR
  Outbox[Outbox insert] --> Wal[Postgres WAL]
  Wal --> Connect[Debezium Connect]
  Connect --> Router[Outbox router]
  Router --> Kafka[Kafka topic]
```

## Important code

The connector is not Java in a shop service. It is JSON registered with Kafka Connect:

```json
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "plugin.name": "pgoutput",
  "table.include.list": "public.outbox",
  "slot.name": "orders_outbox",
  "snapshot.mode": "no_data",
  "transforms": "outbox",
  "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
  "transforms.outbox.route.by.field": "topic",
  "transforms.outbox.table.field.event.payload": "payload"
}
```

`pgoutput` is the Postgres logical decoding plugin. The event router is what turns a database row into a Kafka message on `order.order.placed.v1` or `order.order.confirmed.v1`, instead of publishing a raw change event on a Debezium-internal topic.

Connect listens on port 8093. A one-shot `connect-init` container registers this connector after Connect is healthy.

## Trade-offs

Debezium is reliable for local outbox publish, and it is another container plus a replication slot. If Connect is down, orders can still be paid. Email and the other listeners wait until Connect catches up.

The connector skips updates and deletes. The outbox writer only inserts. The poller, when enabled, marks `published_at`. Debezium does not need that column, because it publishes from the insert itself.

Catalog product events never enter this path. They are not rows in `public.outbox`.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- deploy/debezium/orders-outbox.json
- compose.yaml
- services/order-service/src/main/resources/application.yml
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxPoller.java
-->
