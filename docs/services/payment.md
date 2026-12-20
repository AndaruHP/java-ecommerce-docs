# Payment service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Saga tracking](../concepts/saga-tracking.md).

Payment-service is an in-memory mock. It charges an order, can delay for 2 seconds, and keeps a fake payout ledger. Restarting it clears payments.

Port 8087. No gateway route. Callers use the machine token, except admin list which accepts `admin` or `service`.

## Internal flow

Charge saves a `PENDING` payment, then:

- `SUCCESS`: mark `SUCCEEDED`, write ledger, webhook order-service
- `FAILURE`: mark `FAILED`, webhook order-service
- `DELAY`: return `PENDING`, then after 2 seconds succeed and webhook

The ledger uses fake gross `100000.00` IDR and 10% commission. It ignores the real cart price. Replay re-sends the webhook if the payment is no longer pending.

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

`DELAY` is why checkout can return `PENDING_PAYMENT` and later become `PAID`.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Saga tracking](../concepts/saga-tracking.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/domain/Payment.java
- services/payment-service/src/main/resources/application.yml
-->
