# Shipping service

Read first: [Saga orchestration](../concepts/saga-orchestration.md), [Client credentials](../concepts/client-credentials.md), [Databases per service](../concepts/databases-per-service.md).

Shipping-service is a mock for rates and shipments. Checkout asks it to create a shipment after payment succeeds. Shipments live in Postgres database `shipping`. A restart keeps those rows.

Port 8088. A gateway route exists. The service still requires `service`. The storefront has no shipping screens. Flyway owns the schema. Hikari pool size is 10.

## Internal flow

Rates scale with quantity: JNE REG 15000 IDR and 3 days, JNE YES 22000 and 1 day, JNT EZ 12000 and 4 days, each times quantity. Checkout always asks for courier `JNE`. Create then picks the first matching JNE rate, which is REG. Create is idempotent per order id. Outcome `FAILURE` stores `REJECTED` and fails the call, which makes order-service compensate.

The `shipments` table has a unique constraint on `order_id`, so a second create for the same order returns the existing shipment.

## HTTP API

All require `service`:

- `GET /api/1.0/shipping/rates?quantity=`
- `POST /api/1.0/shipping/shipments`
- `GET /api/1.0/shipping/shipments/{id}`

## Events

None.

## Outbound calls

None.

## Important code

```java
return List.of(
		new Rate("JNE", "REG", 15_000 * quantity, "IDR", 3),
		new Rate("JNE", "YES", 22_000 * quantity, "IDR", 1),
		new Rate("JNT", "EZ", 12_000 * quantity, "IDR", 4));
```

These rates are local constants, not a courier API. The shipment row is what survives a restart.

## Related concepts

[Saga orchestration](../concepts/saga-orchestration.md), [Client credentials](../concepts/client-credentials.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/shipping-service/src/main/java/com/andaru/ecommerce/shipping/application/ShippingService.java
- services/shipping-service/src/main/java/com/andaru/ecommerce/shipping/adapter/out/persistence/JpaShipmentRepository.java
- services/shipping-service/src/main/resources/application.yml
- services/shipping-service/src/main/resources/db/migration/V1__shipments.sql
-->
