# Saga tracking and timeouts

Read first: [Saga orchestration](saga-orchestration.md).

## The problem

A saga can stall. Payment can answer `PENDING` and never call back. The order then sits in `PENDING_PAYMENT` with stock still reserved. Without a stored saga row, the service cannot tell a running checkout from a finished one, and it cannot find work that has passed its deadline.

## The idea

**Saga tracking** stores the saga as its own row: status, last step, start time, and deadline. A timeout job looks for running sagas whose deadline has passed and undoes them.

## Role in this project

Each checkout starts a saga with a 10 second timeout. A scheduled job runs about every second and expires due sagas.

Payment `DELAY` waits 2 seconds, then succeeds by webhook. That delay is inside the 10 second window. If the webhook never arrives, the timeout fails the order.

## How it works here

1. When the order is saved, order-service starts a saga: status `RUNNING`, last step `RESERVED`, deadline = now + 10 seconds.
2. A voucher reserve moves the last step to `VOUCHER`.
3. Success marks `COMPLETED` and last step `SHIPPED`.
4. Compensation marks `COMPENSATED` and last step `RELEASED`.
5. Timeout marks `TIMED_OUT`, releases stock and voucher, and fails the order if it is still pending.

```mermaid
flowchart TD
  Start[Saga RUNNING] --> Wait[Wait for payment]
  Wait -->|success and ship| Done[COMPLETED]
  Wait -->|fail| Comp[COMPENSATED]
  Wait -->|deadline| Time[TIMED_OUT]
```

## Important code

The saga starts with a deadline, not with an open-ended wait:

```java
public static Saga start(UUID orderId, Instant now, Duration timeout) {
	return new Saga(orderId, Status.RUNNING, Step.RESERVED, 0, now, now.plus(timeout));
}
```

The timeout job is a thin scheduler around the application method:

```java
@Scheduled(fixedDelayString = "${saga.poll-delay-ms:1000}")
void expireDue() {
	orders.expireDue();
}
```

`expireDue` loads expired running sagas. For each one it checks the deadline again, and it only fails the order if the status is still `PENDING_PAYMENT`. A payment that arrived just before the job ran is left alone.

The buyer can read the saga with `GET /api/1.0/orders/{id}/saga`. That endpoint checks ownership by JWT `sub`, the same way order reads do.

## Trade-offs

A stored deadline makes a stuck `DELAY` visible and recoverable. Two ceilings remain. The mock shipping outcome for a delayed payment is kept in a process-local map. If order-service restarts during `DELAY`, the webhook can still pay the order, and shipping then defaults to `SUCCESS`. If payment-service restarts during `DELAY`, the `PENDING` payment row stays in Postgres, and the in-process delay task is lost. The saga timeout then fails the order.

The saga row has a version field, but the teaching timeout path does not yet use that version as a cross-instance lock.

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/domain/Saga.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/schedule/SagaTimeoutJob.java
- services/order-service/src/main/resources/application.yml
- services/payment-service/src/main/resources/application.yml
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/schedule/SleepLater.java
-->
