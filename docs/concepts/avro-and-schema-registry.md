# Avro and Schema Registry

Read first: [Kafka basics](kafka-basics.md), [Transactional outbox](transactional-outbox.md).

## The problem

A Kafka message is bytes. Producer and consumer must agree on how those bytes become fields. JSON is easy to read, and it does not stop a producer from renaming a field. A consumer then fails at runtime, often in production, on a message that still looks like JSON.

`order.placed` is the event inventory must decode correctly. A broken payload there is worse than a broken confirmation mail.

## The idea

**Avro** is a binary serialization format with a schema. The schema names each field and its type. **Schema Registry** stores those schemas and gives each one an id.

The producer writes a magic byte, the schema id, then the Avro binary. The consumer reads the id, fetches the schema, and decodes the rest. If the schema is incompatible, registration fails before bad messages pile up.

## Role in this project

Only `order.order.placed.v1` uses Avro. `order.order.confirmed.v1` and `catalog.catalog.product.changed.v1` stay JSON.

The schema subject is `order.order.placed.v1-value`. Local Schema Registry listens on port 8091. Tests can point the registry URL at `memory`.

## How it works here

1. Order-service builds an `OrderPlaced` record: `orderId`, `sku`, `quantity`.
2. The encoder registers the schema if needed, then writes magic byte `0`, the 4-byte schema id, and the Avro body.
3. Those bytes go into the outbox payload, not straight to Kafka.
4. Debezium publishes the same bytes.
5. Inventory decodes with the same schema and Schema Registry.

```mermaid
flowchart LR
  Order[Order-service] --> Encode[Avro encode]
  Encode --> Outbox[Outbox bytes]
  Outbox --> Kafka[Kafka]
  Kafka --> Decode[Inventory decode]
  Encode --> Registry[Schema Registry]
  Decode --> Registry
```

## Important code

The schema is small on purpose:

```json
{
  "type": "record",
  "name": "OrderPlaced",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "sku", "type": "string"},
    {"name": "quantity", "type": "int"}
  ]
}
```

The encoder writes the Confluent-style header: magic byte, then schema id, then Avro:

```java
out.write(MAGIC);
out.write(ByteBuffer.allocate(4).putInt(id).array());
var encoder = EncoderFactory.get().binaryEncoder(out, null);
```

Inventory's listener receives `byte[]`, not a JSON object. That is the visible difference from the confirmed-order listeners, which call a JSON mapper.

## Trade-offs

Avro plus a registry makes the placed-order contract explicit. The cost is another local service and binary payloads that are harder to read in Kafka UI than JSON.

This project does not put every event on Avro. Confirmation and catalog changes stayed JSON. That is a teaching split, not a claim that JSON is always enough.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/resources/avro/order-placed.avsc
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OrderPlacedAvro.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/OrderPlacedListener.java
- services/order-service/src/main/resources/application.yml
-->
