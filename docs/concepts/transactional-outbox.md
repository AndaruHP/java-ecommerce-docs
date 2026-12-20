# Transactional outbox

Read first: [Kafka basics](kafka-basics.md), [Databases per service](databases-per-service.md).

## The problem

Checkout must do two writes that belong together: save the order, and announce that the order exists. Those writes go to two systems, Postgres and Kafka.

If the service saves the order and then Kafka is down, the order exists and nobody hears about it. If the service publishes to Kafka first and then the database save fails, listeners react to an order that does not exist. That pair of failures is the **dual-write problem**.

## The idea

The **outbox** is a table in the same database as the business row. The service writes the event into that table in the same **transaction** as the order. A transaction commits completely or not at all.

A later publisher copies new outbox rows to Kafka. The checkout request does not talk to Kafka.

## Role in this project

Order-service uses an outbox for both order events. Catalog-service does not. Catalog saves MongoDB and then publishes Kafka itself.

Locally, Debezium is the publisher. An in-process poller exists for tests and is off by default.

## How it works here

1. Checkout opens one Postgres transaction.
2. Inside that transaction it saves the order, enqueues the outbox row, remembers the idempotency key, and starts the saga.
3. The transaction commits. The order and the event both exist, or neither does.
4. Debezium reads the committed outbox row from the Postgres write-ahead log and publishes it to Kafka.

The outbox row stores the topic, the message key, the payload bytes, and a `traceparent` so the later publish can continue the same trace.

```mermaid
flowchart TD
  Tx[One Postgres transaction] --> Order[Order row]
  Tx --> Outbox[Outbox row]
  Tx --> Key[Idempotency key]
  Tx --> Saga[Saga row]
  Outbox --> Pub[Debezium]
  Pub --> Kafka[Kafka]
```

## Important code

The checkout transaction is the whole point of the pattern:

```java
var saved = transactions.execute(status -> {
	var created = orders.save(order);
	events.orderPlaced(created);
	keys.remember(idempotencyKey, created.id());
	var saga = Saga.start(created.id(), clock.instant(), timeout);
	sagas.save(saga);
	return created;
});
```

`events.orderPlaced` does not send Kafka. It writes the outbox:

```java
public void orderPlaced(Order order) {
	outbox.enqueue(
			OrderPlacedMessage.TOPIC,
			order.id().toString(),
			avro.encode(OrderPlacedMessage.from(order)),
			TraceParents.current(tracer, propagator));
}
```

The payload is already encoded. For `order.placed` those bytes are Avro. For `order.confirmed` they are JSON. The outbox does not care which format it stores.

The poller is a separate bean, created only when `outbox.poller.enabled` is `true`:

```java
@ConditionalOnProperty(name = "outbox.poller.enabled", havingValue = "true")
class OutboxPoller {
	@Scheduled(fixedDelayString = "${outbox.poll-delay-ms:500}")
	@Transactional
	public void publishBatch() {
		for (var row : outbox.claimUnpublished(20)) {
			// send to Kafka, then mark published
		}
	}
}
```

Default config sets that flag to `false`. Do not run the poller and Debezium together, or the same row can be published twice.

## Trade-offs

The outbox makes "save and announce" safe for orders. The cost is delay: Kafka sees the event after commit, not during the HTTP call.

The payload column started as text and later became bytes, because Avro is binary. Debezium's outbox router is configured to read that payload field and route by the topic column.

Catalog still dual-writes. MongoDB is not the orders database, so this outbox does not cover product-changed events.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxOrderEventPublisher.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/persistence/JpaOutbox.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxPoller.java
- services/order-service/src/main/resources/application.yml
- services/order-service/src/main/resources/db/migration/V1__orders_and_outbox.sql
-->
