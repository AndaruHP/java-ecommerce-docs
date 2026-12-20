!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Retry and dead-letter topics](../concepts/retry-and-dlt.md).

# M21 — Retry and dead-letter topic

## What it is

A poison message is one the listener **cannot** process, every time: a bug, a payload we refuse. Kafka keeps that offset until the consumer commits. Without a recoverer, the listener retries forever and **blocks the partition** — later orders on the same key never run.

`DefaultErrorHandler` retries a few times (`FixedBackOff(100ms, 2)` → 3 attempts), then `DeadLetterPublishingRecoverer` copies the record to `order.order.placed.v1.dlt` and **commits the original offset**. The next record proceeds.

```
order.order.placed.v1
        │
        ├─ sku=POISON  → fail, fail, fail → .dlt  (offset committed)
        └─ sku=MUG-RED → inbox as usual
```

`POISON` is a stand-in in the listener (not a domain rule) so we can force a failure without waiting for a real bug. Inbox is not written for that record.

Spring Kafka 4’s default DLT suffix is `-dlt`. We set `.dlt` on purpose so the name stays `*.v1.dlt`. Partition `-1` lets the broker pick; the DLT need not have the same partition count as the source.

**Ceiling:** blocking retries on the listener thread (not retry topics). No DLT consumer yet — inspect in Kafka UI. Deserialization failures need `ErrorHandlingDeserializer` (not this milestone). Poller retries are still “leave `published_at` null.”

## Why we need it now

Inbox stops *successful* duplicates. It does not stop a record that throws. One bad JSON or handler bug would stall checkout events for that partition. DLT is the parking lot.

## Alternatives and trade-off

- **Retry topics** (`@RetryableTopic`): another topic per delay, more moving parts. Blocking backoff is enough to see the idea.
- **Skip and log:** offset moves, the poison is gone. DLT keeps the bytes to inspect.
- **Stop the consumer:** safe, but the whole group stalls until a human fixes it.

## Where it lives

- `KafkaRetryConfig` — `DefaultErrorHandler` + `DeadLetterPublishingRecoverer`
- `OrderPlacedListener` — throws on sku `POISON`
- DLT topic `order.order.placed.v1.dlt`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd test
```

With Kafka UI (`http://localhost:8085`), publish JSON with `"sku":"POISON"` to `order.order.placed.v1`. After three failures it appears on `order.order.placed.v1.dlt` (headers include the exception). A following `MUG-RED` still lands in `inbox`.

## Questions

1. Why would retrying forever be worse than losing one message?
2. Why is the DLT a *different topic*, not a table next to inbox?
3. After the poison is in the DLT, who is supposed to look at it?
