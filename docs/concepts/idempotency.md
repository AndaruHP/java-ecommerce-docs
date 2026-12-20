# Idempotency

Read first: [Saga orchestration](saga-orchestration.md), [HTTP API design](http-api-design.md).

## The problem

A buyer can double-click Place order. A browser or proxy can retry a POST after a timeout, even if the first call actually succeeded. Checkout reserves stock and charges payment. Running that path twice would reserve twice and create two orders for one cart.

HTTP POST is not idempotent by default. Two identical POSTs are two attempts, unless the server recognizes them as the same attempt.

## The idea

**Idempotency** means doing the same operation twice has the same effect as doing it once. An **idempotency key** is a client-chosen name for one attempt. The server stores the key with the result. A repeat of the same key returns the first result instead of starting over.

## Role in this project

Checkout requires the `Idempotency-Key` header. The key must be 1 to 64 characters. Order-service stores the key with the new order id in the same transaction as the order.

Notification uses a weaker form of the same idea: one delivery row per order id. A repeated confirmed event does not send a second mail.

Shipping create is idempotent per order id. Promotion reserve is idempotent per order id.

## How it works here

1. The client sends `POST /api/1.0/orders` with a fresh `Idempotency-Key`.
2. Order-service looks up that key.
3. If the key already maps to an order, it returns that order and does not reserve stock again.
4. If the key is new, checkout continues.
5. When the order is saved, the key is remembered in the same Postgres transaction.

```mermaid
flowchart TD
  Post[POST orders with key] --> Seen{Key already stored?}
  Seen -->|yes| First[Return the first order]
  Seen -->|no| Place[Run checkout]
  Place --> Store[Store key with order id]
```

## Important code

The lookup happens before cart read and stock reserve:

```java
var existing = keys.findOrderId(idempotencyKey);
if (existing.isPresent()) {
	return orders.findById(existing.get()).orElseThrow(() -> new OrderNotFoundException(existing.get()));
}
```

The remember call sits inside the checkout transaction, with the order and the outbox row. If that transaction rolls back, the key is not stored, and a retry can try again.

The storefront creates a new key per click with `crypto.randomUUID()`. A retry of the **same** click must reuse the same key. A new click is a new attempt and needs a new key.

## Trade-offs

The key makes a double submit safe for one buyer action. The ceiling: the key is not scoped by buyer in the lookup shown above. The client must not reuse another attempt's key.

Cart add is **not** idempotent. Two adds of the same SKU increase quantity. Redis GET+SET on the cart is also not atomic under concurrent adds.

Inventory reserve is not idempotent either. A retried reserve after a timeout can decrement stock twice if the first call actually succeeded. That is why checkout retries of the whole order rely on the idempotency key, not on reserve being safe to repeat.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/notification-service/src/main/java/com/andaru/ecommerce/notification/application/NotificationService.java
- frontend/js/app.js
-->
