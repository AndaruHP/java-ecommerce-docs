!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Avro and Schema Registry](../concepts/avro-and-schema-registry.md).

# M28 — Avro and Schema Registry

## What it is

M18’s JSON is easy to read in Kafka UI and easy to **break**. Rename `sku` to `skuCode` and inventory still compiles — it just never sees mugs. Avro plus a **schema registry** makes that a 409 at produce time, not a silent consumer.

```
outbox still JSON (our diary)
poller  →  register schema  →  Confluent wire (magic 0 + schema id + Avro bytes)  →  Kafka
inventory  →  fetch schema by id  →  decode with local reader schema
```

Subject: `order.order.placed.v1-value` (TopicNameStrategy). Compatibility **BACKWARD**: a consumer on the new schema can read data written with the previous one. You may **add a field with a default**. You may **not** add a required field.

`SchemaCompatibilityTest` shows both: optional `source` is accepted; required `currency` is `IncompatibleSchemaException`. Tests use an in-memory registry (`schema.registry.url=memory`). Local run uses Confluent Schema Registry on **8091** (8081 is inventory).

No shared event JAR. Each service has a copy of `order-placed.avsc`. The registry is the contract.

**Ceiling:** outbox rows stay JSON; only the Kafka value is Avro. Two copies of the codec (order encode, inventory decode). HTTP registry is a small RestClient, not `kafka-avro-serializer` (no extra Maven repo).

## Why we need it now

The saga is inspectable (M27). Next is Debezium (M29), which speaks Avro/registry in this ecosystem. Feel the JSON pain once, then lock the contract.

## Alternatives and trade-off

- **Protobuf:** equally valid; Avro is the Kafka/Debezium default.
- **JSON Schema in the registry:** still text on the wire; Avro is compact and has a reader/writer story.
- **Confluent serde + extra Maven repo:** fewer lines, another repository. RestClient + Apache Avro is enough to see the wire format.
- **Shared `events` module:** couples deploy cycles. Duplicate the `.avsc`.

## Where it lives

- `services/*/src/main/resources/avro/order-placed.avsc`
- `OrderPlacedAvro` + `MemorySchemaRegistry` / `HttpSchemaRegistry`
- `compose.yaml` — `schema-registry` 8091; Kafka UI pointed at it
- `schema.registry.url` (default `http://localhost:8091`)

## Verify

```powershell
docker compose up -d kafka schema-registry kafka-ui
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test "-Dtest=SchemaCompatibilityTest,OrderPlacedPublisherIT"
cd ..\inventory-service
.\mvnw.cmd test "-Dtest=OrderPlacedListenerIT"
```

Place an order and open `http://localhost:8085`. The value should be Avro (schema id), not `{"orderId":...}`. `GET http://localhost:8091/subjects` lists `order.order.placed.v1-value`.

## Questions

1. Why is BACKWARD “new reader, old writer” — and why does a field need a default?
2. Why keep JSON in the outbox table at all?
3. Who is the source of truth for the event shape: the Java record, the `.avsc`, or the registry?
