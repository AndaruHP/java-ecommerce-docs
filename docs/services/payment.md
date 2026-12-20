# Payment service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Saga tracking](../concepts/saga-tracking.md), [Databases per service](../concepts/databases-per-service.md).

Payment-service is a mock charger. It charges an order, can delay for 2 seconds, and keeps a fake payout ledger. Payments live in Postgres database `payments`. A restart keeps the payment rows.

Port 8087. No gateway route. Callers use the machine token, except admin list which accepts `admin` or `service`. Flyway owns the schema. Hikari pool size is 10.

## Internal flow

Charge saves a `PENDING` payment, then:

- `SUCCESS`: mark `SUCCEEDED`, write ledger, webhook order-service
- `FAILURE`: mark `FAILED`, webhook order-service
- `DELAY`: return `PENDING`, then after 2 seconds succeed and webhook

The ledger uses fake gross `100000.00` IDR and 10% commission. It ignores the real cart price. Replay re-sends the webhook if the payment is no longer pending.

The delay itself is a virtual thread inside the process. If payment-service restarts during `DELAY`, the `PENDING` row survives, but that delayed task does not. The order saga can then time out.

## HTTP API

- `POST /api/1.0/payments`: service
- `GET /api/1.0/payments`: admin or service
- `GET /api/1.0/payments/{id}`: service
- `POST /api/1.0/payments/{id}/replay`: service

## Events

None. Completion is an HTTP webhook to `POST /api/1.0/orders/payments/webhook` with `X-Webhook-Secret`.

## Outbound calls

Order-service webhook. Failures are logged. There is no automatic retry except manual replay.

## Important code

```java
public Payment charge(UUID orderId, Payment.Outcome outcome) {
	var payment = payments.save(new Payment(UUID.randomUUID(), orderId, outcome, Payment.Status.PENDING));
	switch (outcome) {
		case SUCCESS -> complete(payment, Payment.Status.SUCCEEDED);
		case FAILURE -> complete(payment, Payment.Status.FAILED);
		case DELAY -> later.afterDelay(() -> complete(payment.id(), Payment.Status.SUCCEEDED));
	}
	return payments.findById(payment.id()).orElse(payment);
}
```

`DELAY` is why checkout can return `PENDING_PAYMENT` and later become `PAID`. The `PENDING` row is already in Postgres before the delay starts.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Saga tracking](../concepts/saga-tracking.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/persistence/JpaPaymentRepository.java
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/schedule/SleepLater.java
- services/payment-service/src/main/resources/application.yml
- services/payment-service/src/main/resources/db/migration/V1__payments.sql
-->
