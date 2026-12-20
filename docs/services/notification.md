# Notification service

Read first: [Kafka basics](../concepts/kafka-basics.md), [Synchronous vs asynchronous](../big-picture/sync-vs-async.md), [Databases per service](../concepts/databases-per-service.md).

Notification-service listens for confirmed orders, sends one email through Mailpit, and keeps a delivery log in Postgres database `notifications`. A restart keeps that log, so a repeated Kafka message does not send a second email.

Port 8090. SMTP to Mailpit on port 1025. Mailpit UI is port 8025. Flyway owns the schema. Hikari pool size is 10.

## Internal flow

A JSON `order.order.confirmed.v1` message arrives. If that order id already has a delivery, the handler returns it. Otherwise it sends mail to the configured demo address `buyer@marketplace.local` and saves the delivery. Every confirmation goes to that same mailbox, not to the buyer's identity email.

## HTTP API

- `GET /api/1.0/notifications/deliveries/{orderId}`: service

A gateway route exists. The storefront does not call it.

## Events

Consumes `order.order.confirmed.v1`, group `notification-service`. No dead-letter topic.

## Outbound calls

SMTP to Mailpit.

## Important code

```java
if (existing.isPresent()) {
	return existing.get();
}
mail.send(buyerEmail, "Order confirmed", body);
return deliveries.save(new Delivery(orderId, buyerEmail, sku, quantity, clock.instant()));
```

The order-id check is what makes a repeated Kafka message safe for mail. That check reads Postgres, so a restart still sees the earlier delivery.

## Related concepts

[Kafka basics](../concepts/kafka-basics.md), [Synchronous vs asynchronous](../big-picture/sync-vs-async.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/notification-service/src/main/java/com/andaru/ecommerce/notification/application/NotificationService.java
- services/notification-service/src/main/java/com/andaru/ecommerce/notification/adapter/out/persistence/JpaDeliveryLog.java
- services/notification-service/src/main/resources/application.yml
- services/notification-service/src/main/resources/db/migration/V1__deliveries.sql
-->
