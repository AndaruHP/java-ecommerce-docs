!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Debezium](../concepts/debezium.md).

# M29 — Debezium CDC

## What it is

M19’s poller is application code that `SELECT … FOR UPDATE SKIP LOCKED`s the outbox, talks to Kafka, then stamps `published_at`. That works, and it still holds a DB row while doing I/O.

Debezium reads the **Postgres WAL** instead. The order transaction only writes `orders` + `outbox`. After COMMIT, the insert is in the log. Kafka Connect + the Outbox Event Router copy that insert onto `order.order.placed.v1`. Order-service does not send the domain event.

```
POST /orders
  BEGIN
    INSERT orders
    INSERT outbox  (topic, key, Avro bytes, traceparent)
  COMMIT
        │
        ▼  WAL  (wal_level=logical)
  Debezium PostgresConnector  slot orders_outbox
        │
        ▼  EventRouter
  topic order.order.placed.v1
  key   message_key
  value payload bytes as-is (Confluent Avro)
  header traceparent
```

Avro is encoded **when enqueueing** (Schema Registry in the checkout path). Debezium uses `BinaryDataConverter` so it does not re-serialize. Inventory still decodes M28’s wire format.

The poller remains behind `outbox.poller.enabled` (default **false**) so tests can copy the same bytes without a Connect container. Do not run the poller and Debezium together — duplicate messages.

`published_at` is the poller’s bookmark. Debezium’s bookmark is the replication slot / `connect.offsets`. Production rows stay `published_at IS NULL`; that is expected.

**Ceiling:** checkout now needs the Schema Registry (encode in the TX). Connect REST is on **8093** (8083 is catalog). `snapshot.mode=no_data` so old outbox rows are not republished. EventRouter destination topic is hardcoded to `order.order.placed.v1` (one event type). Existing Postgres volumes must be restarted with `wal_level=logical` and `ALTER USER orders WITH REPLICATION`.

## Why we need it now

The poller taught dual-write. CDC is the original target: lower lag, no polling load, no Kafka producer in the app for this event.

## Alternatives and trade-off

- **Keep the poller:** fewer containers, I/O under a row lock, extra DB load.
- **Debezium Server:** one process, no Connect REST. Connect is what Kafka shops actually run.
- **Expand JSON + AvroConverter:** Debezium infers a schema (`quantity` may become long). Copying our bytes keeps M28’s `.avsc`.
- **Testcontainers Connect:** too heavy for CI; tests enable the poller.

## Where it lives

- Flyway `V6__outbox_payload_bytea.sql`
- `OutboxOrderEventPublisher` — encode Avro into `BYTEA`
- `OutboxPoller` — `outbox.poller.enabled` (tests / fallback)
- `compose.yaml` — `wal_level=logical`, `quay.io/debezium/connect:3.7.1.Final` on 8093, `connect-init`
- `deploy/debezium/orders-outbox.json`
- `deploy/postgres/init.sql` — `REPLICATION` on `orders`

## Verify

Existing `inventory_pg` volume: restart Postgres so `wal_level=logical` applies, then grant replication once.

```powershell
docker compose up -d postgres
docker compose exec postgres psql -U inventory -d postgres -c "ALTER USER orders WITH REPLICATION;"
docker compose up -d kafka schema-registry connect connect-init kafka-ui
```

Wait until `GET http://localhost:8093/connectors/orders-outbox/status` is `RUNNING`. Place an order with the poller **off**. Kafka UI `http://localhost:8085` should show Avro on `order.order.placed.v1`. `published_at` on the outbox row stays null.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test "-Dtest=OrderPlacedPublisherIT,SchemaCompatibilityTest"
```

## Questions

1. Why is the WAL a better “queue” than `SELECT … SKIP LOCKED`?
2. Why encode Avro in the outbox row instead of letting Connect talk to the registry?
3. What happens if the poller and Debezium both run?
