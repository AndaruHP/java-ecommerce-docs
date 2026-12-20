!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Kafka basics](../concepts/kafka-basics.md).

# M18 — Kafka JSON

## What it is

Checkout still **reserves stock over HTTP**. After the order is saved, order-service **also** publishes JSON to Kafka. Inventory **listens**. That is the first event in the marketplace: `order.order.placed.v1`.

Topic name: `<domain>.<entity>.<event>.v1` → `order.order.placed.v1`. Key is `orderId` so one order stays on one partition.

```
POST /orders → reserve HTTP → save HashMap → KafkaTemplate.send
                                                    ↓
                                         inventory @KafkaListener
                                         (records the order id; does not reserve again)
```

JSON body (no Avro yet): `{"orderId":"...","sku":"MUG-RED","quantity":2}`. Each service has its own `OrderPlacedMessage` record — no shared JAR.

Boot 4 / Spring Kafka 4: use `JacksonJsonSerializer` / `JacksonJsonDeserializer` (Jackson 3, `tools.jackson`). The old `JsonSerializer` still wants Jackson 2 (`com.fasterxml.jackson`) and fails with `NoClassDefFoundError: JavaType`. YAML keys like `spring.json.add.type.headers` must be quoted `[spring.json.add.type.headers]` or they nest as maps.

Compose: **Kafka 4.1 KRaft** (no ZooKeeper) on **9092**, **Kafka UI** on **8085**. Host apps use `localhost:9092`; UI uses `kafka:19092` on the Docker network.

**Ceiling:** save then publish is a **dual write**. If Kafka is down after `orders.save`, the HTTP order exists and stock is reserved but there is no event. Transactional outbox is **M19**. Listener does **not** call `reserve` (that would double-subtract). Duplicates/DLT come later.

## Why we need it now

HTTP request/response cannot fan-out to notification, search, ledger. A log you can replay is the shape for those. JSON first so you can read the payload in Kafka UI before Avro (M28).

## Alternatives and trade-off

- **Replace HTTP reserve with the event:** inventory would be eventually consistent; checkout could return before stock is locked. Keep HTTP for the in-request guarantee.
- **RabbitMQ:** fine for tasks, no durable replay of the same order stream.
- **Shared module for the event class:** couples deploy cycles. Duplicate a three-field record.
- **Embedded Kafka in tests only:** faster, not the broker in Compose. ITs use Testcontainers `apache/kafka:4.1.0`.

## Where it lives

- `OrderEventPublisher` port + `KafkaOrderEventPublisher`
- `OrderPlacedListener` + `OrderPlacedHandler` (in-memory set of heard ids)
- `compose.yaml` — `kafka`, `kafka-ui`
- `spring.kafka.*` on order (producer) and inventory (consumer)

## Verify

```powershell
docker compose up -d kafka kafka-ui
```

Open `http://localhost:8085`. Place an order (alice JWT, inventory + order running). Topic `order.order.placed.v1` shows the JSON. Key = order id.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
cd ..\inventory-service
.\mvnw.cmd test
```

## Questions

1. Why publish *after* `save`, and what breaks if Kafka is down at that moment?
2. Why is the topic not named `orders` or `inventory-events`?
3. Why doesn't the listener call `stock.reserve` again?
