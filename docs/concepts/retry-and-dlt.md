# Retry and dead-letter topics

Read first: [Kafka basics](kafka-basics.md), [Avro and Schema Registry](avro-and-schema-registry.md).

## The problem

A consumer can fail for two different reasons. Kafka or the database may blip, and the same message would succeed a moment later. Or the message itself may be bad, and retrying forever would block the partition.

If the consumer crashes without a policy, Kafka redelivers. If the consumer skips the failure, the fact is lost.

## The idea

A **retry** repeats a failed consume a few times, with a wait. A **dead-letter topic** (DLT) is a side topic for messages that still fail after those retries. The original topic can move on. A human, or a later tool, can inspect the dead letter.

## Role in this project

Only inventory-service has this policy, and only for `order.order.placed.v1`. The dead-letter topic is `order.order.placed.v1.dlt`.

The listener throws on purpose when the SKU is `POISON`. That is a stand-in for a bad message, so the retry and DLT path can be forced.

## How it works here

1. Inventory receives a placed-order message and tries to decode and handle it.
2. If the handler throws, Spring Kafka's error handler retries.
3. The backoff is fixed: 100 ms wait, 2 retries after the first attempt.
4. If it still fails, a recoverer publishes the record to `topic + ".dlt"`.
5. The consumer can continue with later messages.

```mermaid
flowchart TD
  Msg[Placed-order message] --> Handle[Decode and handle]
  Handle -->|ok| Done[Inbox recorded]
  Handle -->|fail| Retry{Retries left?}
  Retry -->|yes| Handle
  Retry -->|no| Dlt[order.order.placed.v1.dlt]
```

## Important code

```java
var recoverer = new DeadLetterPublishingRecoverer(
		kafka, (record, exception) -> new TopicPartition(record.topic() + DLT_SUFFIX, -1));
return new DefaultErrorHandler(recoverer, new FixedBackOff(100L, 2L));
```

`FixedBackOff(100L, 2L)` means 100 milliseconds between attempts, and 2 retries. The recoverer keeps the original topic name and adds `.dlt`. Partition `-1` lets Kafka choose the partition.

The inbox is the other half of safe consume. A successful handle records the order id. A poison message never reaches a successful inbox write.

## Trade-offs

Retry plus DLT keeps one bad placed-order message from stalling inventory forever. The ceiling: the other consumers have no DLT. A bad confirmation JSON can fail notification, review, or recommendation without this recoverer.

Retry does not make the handler idempotent by itself. The inbox does that for successful repeats.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/KafkaRetryConfig.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/OrderPlacedListener.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/application/OrderPlacedHandler.java
-->
