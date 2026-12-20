# Promotion service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Databases per service](../concepts/databases-per-service.md).

Promotion-service holds voucher quota in memory. The seed voucher is `SAVE10`, 10% off, remaining 100.

Port 8089. No gateway route. Calls require `service`.

## Internal flow

Reserve is idempotent per order id. An unknown or exhausted code is rejected. Release restores quota for that order. Restart resets the seed quota.

Order-service reserves the voucher after stock reserve and before the order transaction. If voucher reserve fails, stock is released and checkout stops.

## HTTP API

- `POST /api/1.0/promotions/reservations`: service
- `POST /api/1.0/promotions/reservations/{orderId}/release`: service

## Events

None.

## Outbound calls

None.

## Important code

```java
InMemoryVouchers() {
	byCode.put("SAVE10", new Voucher("SAVE10", 10, 100));
}
```

The percent-off lives on the reservation. Payment's ledger still uses the fake gross, not this percent.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/out/memory/InMemoryVouchers.java
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/in/web/PromotionController.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
-->
