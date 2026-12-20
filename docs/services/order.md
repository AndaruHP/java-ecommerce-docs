# Order service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Transactional outbox](../concepts/transactional-outbox.md), [Idempotency](../concepts/idempotency.md), [Client credentials](../concepts/client-credentials.md).

Order-service owns checkout, orders, sagas, idempotency keys, and the outbox. It is the saga conductor.

Port 8082. Postgres database `orders`. Virtual threads and Hikari pool 10. Saga timeout 10 seconds.

## Internal flow

1. Require `Idempotency-Key`. If the key is known, return the first order.
2. Read the cart with the buyer token. Reject an empty cart or more than one SKU.
3. Reserve stock with the machine token. Optionally reserve a voucher. Stock is reserved **before** the order row is committed.
4. In one transaction: save `PENDING_PAYMENT`, enqueue `order.placed`, remember the key, start the saga.
5. Charge payment. `DELAY` returns while the order is still pending.
6. On success, mark paid, ship, enqueue `order.confirmed`, try to clear the cart.
7. On failure or timeout, release stock and voucher, mark `FAILED`.

Buyer reads use JWT `sub`. The payment webhook uses a shared secret, not Alice's token.

## HTTP API

- `POST /api/1.0/orders`: customer. Headers: `Idempotency-Key`, `X-Mock-Payment`, `X-Mock-Shipping`, optional `X-Voucher`
- `GET /api/1.0/orders`, `GET /api/1.0/orders/{id}`, `GET /api/1.0/orders/{id}/saga`: customer, own orders only
- `POST /api/1.0/orders/payments/webhook`: shared secret `X-Webhook-Secret`

## Events

Outbox rows for Avro `order.order.placed.v1` and JSON `order.order.confirmed.v1`. Debezium publishes them locally. The poller is off by default.

## Outbound calls

- Cart: buyer JWT
- Inventory, payment, shipping, promotion: machine token from client credentials
- Schema Registry: Avro encode

Resilience4j wraps only the inventory client.

## Important code

```java
@PostMapping
@PreAuthorize("hasRole('customer')")
public ResponseEntity<OrderResponse> place(
		@RequestHeader("Idempotency-Key") String idempotencyKey,
		@AuthenticationPrincipal Jwt jwt) {
	var created = orders.place(idempotencyKey, mockPayment, mockShipping, voucher, jwt.getSubject());
	return ResponseEntity.status(HttpStatus.CREATED).body(OrderResponse.from(created));
}
```

The controller is thin. The saga lives in `OrderService.place`.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Transactional outbox](../concepts/transactional-outbox.md), [Idempotency](../concepts/idempotency.md), [Client credentials](../concepts/client-credentials.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/order-service/src/main/resources/application.yml
-->
