# Promotion service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Databases per service](../concepts/databases-per-service.md).

Promotion-service holds voucher quota in Postgres database `promotions`. The seed voucher is `SAVE10`, 10% off, remaining 100. Flyway inserts that seed once. A restart keeps remaining quota and reservations.

Port 8089. No gateway route. Calls require `service`. Hikari pool size is 10.

## Internal flow

Reserve is idempotent per order id. An unknown or exhausted code is rejected. Release restores quota for that order. Reserve locks the voucher row, decrements `remaining`, and writes a reservation.

Order-service reserves the voucher after stock reserve and before the order transaction. If voucher reserve fails, stock is released and checkout stops.

## HTTP API

- `POST /api/1.0/promotions/reservations`: service
- `POST /api/1.0/promotions/reservations/{orderId}/release`: service

## Events

None.

## Outbound calls

None.

## Important code

```sql
INSERT INTO vouchers (code, percent_off, remaining) VALUES ('SAVE10', 10, 100);
```

That seed runs with Flyway, not on every process start. The percent-off lives on the reservation. Payment's ledger still uses the fake gross, not this percent.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/application/PromotionService.java
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/out/persistence/JpaVoucherRepository.java
- services/promotion-service/src/main/java/com/andaru/ecommerce/promotion/adapter/out/persistence/SpringDataVoucherRepository.java
- services/promotion-service/src/main/resources/db/migration/V1__vouchers.sql
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
-->
