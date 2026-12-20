# Kafka basics

Read first: [Synchronous vs asynchronous](../big-picture/sync-vs-async.md), [Microservices](microservices.md).

## The problem

Checkout has to finish while the buyer is waiting. After that, other jobs still need to happen: send mail, remember that the buyer may review, update recommendations. If order-service called those jobs over HTTP and waited, a slow mail server would hold the Place order response. If order-service called none of them, those jobs would never run.

The same split appears when a product is created. Catalog-service must save the product. Search-service must learn about it. Catalog should not wait for OpenSearch.

## The idea

**Kafka** is a distributed log of messages. A **producer** appends a message. A **consumer** reads later, at its own pace. A **topic** is a named stream inside that log.

The producer does not wait for consumers to finish. A consumer that is down for a moment can catch up when it returns, as long as Kafka still holds the messages.

A **consumer group** is a named set of consumers that share the work of reading a topic. Each service in this shop uses its own group name, so notification, review, and recommendation each receive every confirmed-order message.

## Role in this project

Kafka is the later path. HTTP is the waiting path. Checkout uses HTTP for cart, stock, payment, and shipping. It uses Kafka for reactions that may lag.

This shop has three topics:

| Topic | Format | Written when | Who reads it |
| --- | --- | --- | --- |
| `order.order.placed.v1` | Avro | Checkout saves a new order | inventory-service |
| `order.order.confirmed.v1` | JSON | Payment and shipping succeed | notification, review, recommendation |
| `catalog.catalog.product.changed.v1` | JSON | A product is created, renamed, or hidden | search-service |

Inventory's listener does **not** reserve stock. Stock was already reserved over HTTP during checkout. The listener only records the order id in an inbox table, so a repeated message is not treated as a new fact.

## How it works here

1. Order-service commits the order and an outbox row in one Postgres transaction. It does not send Kafka from the checkout thread.
2. Debezium later copies that outbox row to the topic named on the row.
3. Each consumer group reads the topic and runs its own handler.
4. Catalog takes a different path. After MongoDB save, it publishes `catalog.catalog.product.changed.v1` directly. That path has no outbox.

```mermaid
flowchart LR
  Order[Order-service] --> Outbox[Outbox]
  Outbox --> Kafka[Kafka]
  Kafka --> Inventory[Inventory inbox]
  Kafka --> Notify[Notification]
  Kafka --> Review[Review]
  Kafka --> Reco[Recommendation]
  Catalog[Catalog] --> Kafka
  Kafka --> Search[Search]
```

## Important code

Inventory listens with a byte payload, because `order.placed` is Avro, not JSON:

```java
@KafkaListener(topics = TOPIC)
void onMessage(byte[] value) {
	var message = avro.decode(value);
	if ("POISON".equals(message.sku())) {
		throw new IllegalArgumentException("poison sku");
	}
	handler.onPlaced(message.orderId());
}
```

The listener decodes the Avro record, then hands the order id to the application handler. The `POISON` SKU is a test hook that forces a failure so retry and the dead-letter topic can be observed.

Notification treats the confirmed event as JSON and sends one mail per order id:

```java
public Delivery confirm(UUID orderId, String sku, int quantity) {
	var existing = deliveries.findByOrderId(orderId);
	if (existing.isPresent()) {
		return existing.get();
	}
	var body = "Order " + orderId + " for " + quantity + " x " + sku + " is confirmed.";
	mail.send(buyerEmail, "Order confirmed", body);
	return deliveries.save(new Delivery(orderId, buyerEmail, sku, quantity, clock.instant()));
}
```

If the same order id arrives twice, the second call returns the existing delivery and does not send a second mail.

## Trade-offs

Kafka lets checkout return before email. The cost is lag and another moving part. If Kafka or a consumer is down, the order can still be `PAID`, and the later job waits.

Catalog's direct publish is simpler than the order outbox, and weaker. A crash between the MongoDB save and the Kafka send can leave search stale until a later product change.

Only inventory has retry and a dead-letter topic on consume. Search, notification, review, and recommendation do not.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/OrderPlacedListener.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/application/OrderPlacedHandler.java
- services/notification-service/src/main/java/com/andaru/ecommerce/notification/application/NotificationService.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxOrderEventPublisher.java
-->
