# Saga orchestration and compensation

Read first: [Microservices](microservices.md), [Idempotency](idempotency.md).

## The problem

Checkout spans several services. Stock lives in inventory. Payment lives in payment-service. Shipping lives in shipping-service. A voucher lives in promotion-service. There is no single database transaction across those programs.

If payment fails after stock was reserved, the reserved quantity must come back. If shipping fails after payment succeeded, the order must not stay `PAID` with no shipment. A local Postgres commit cannot undo a remote HTTP call.

## The idea

A **saga** is a process that spans several services and must finish or be undone. This shop uses **orchestration**: one service is the conductor. It calls the others and decides the next step.

**Compensation** is the undo path. It is not a database rollback. It is a new set of calls that reverse earlier successful steps.

## Role in this project

Order-service is the conductor. The happy path is HTTP orchestration, not a chain of Kafka commands. Kafka starts after the saga has already succeeded or failed.

Checkout currently accepts only one SKU from the cart. That keeps the saga small enough to follow.

## How it works here

1. Order-service reads the cart with the buyer's token.
2. It reserves stock with its machine token.
3. If a voucher is present, it reserves the voucher. If that fails, it releases stock and stops.
4. It saves the pending order, outbox event, idempotency key, and saga in one transaction.
5. It charges payment.
6. On `SUCCEEDED`, it marks the order paid and creates a shipment.
7. On shipment success, it writes the confirmed event and marks the saga `COMPLETED`.
8. On payment or shipping failure, it releases stock and voucher, marks the order `FAILED`, and marks the saga `COMPENSATED`.

```mermaid
flowchart TD
  Reserve[Reserve stock] --> Save[Save order and saga]
  Save --> Pay{Payment ok?}
  Pay -->|yes| Ship[Create shipment]
  Ship -->|ok| Done[Saga COMPLETED]
  Pay -->|no| Undo[Compensate]
  Ship -->|fail| Undo
```

## Important code

Payment success and failure share one method. It ignores a second callback if the order is no longer pending:

```java
public synchronized void applyPayment(UUID orderId, String paymentStatus) {
	var order = get(orderId);
	if (order.status() != Order.Status.PENDING_PAYMENT) {
		return;
	}
	if ("SUCCEEDED".equals(paymentStatus)) {
		orders.save(order.paid());
		ship(order);
		return;
	}
	if ("FAILED".equals(paymentStatus)) {
		compensate(order);
	}
}
```

Compensation is explicit undo, not a transaction across services:

```java
private void compensate(Order order) {
	inventory.release(order.sku(), order.quantity());
	releaseVoucher(order);
	orders.save(order.failed());
	finishSaga(order.id(), Saga::compensated);
}
```

Stock is reserved **before** the order row is committed. That is a real gap: a crash after reserve and before commit can leave stock reserved with no order row.

## Trade-offs

One conductor is easier to follow than choreography, where each service reacts to events and nobody owns the whole process. The cost is that order-service must know every checkout collaborator.

`applyPayment` is `synchronized` on one JVM. Two order-service instances would need a stronger saga lock than this teaching code has.

Voucher release failures are ignored. Quota can leak until promotion-service is healthy again. The mock payment is not refunded when shipping fails after a successful charge.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/domain/Saga.java
-->
