!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Shipping service](../services/shipping.md).

# M30 — shipping-service

## What it is

Checkout paid for the mug. Somebody still has to **book a courier**. That is a saga step after payment, not a column on `orders`.

`shipping-service` (port **8088**) is an in-memory mock, same shape as payment: hexagonal, JWT `ROLE_service`, no gateway route. It quotes fake rates and creates a shipment.

```
GET  /api/1.0/shipping/rates?quantity=2
     JNE REG 30000 IDR 3d | JNE YES 44000 IDR 1d | JNT EZ 24000 IDR 4d

POST /api/1.0/shipping/shipments   {orderId, sku, quantity, courier, outcome}
     SUCCESS → 201 CREATED
     FAILURE → 409 Shipment Rejected
```

Order, after `applyPayment` SUCCEEDED, calls `CreateShipment` with courier **JNE** (the REG quote). Header `X-Mock-Shipping`: `SUCCESS` (default) | `FAILURE`. DELAY payment still ships on the webhook — the mock is remembered per order in the order JVM.

Failure after a successful charge: release stock, order `FAILED`, saga `COMPENSATED`. Money is already captured; **refund is later** (payment ledger). Duplicate create for the same `orderId` returns the first shipment.

Saga `lastStep` on success is **SHIPPED** (was PAID). `PAID` remains on the enum for the payment hop you can still see in the code path, not as a terminal step.

**Ceiling:** in-memory (plan said Postgres). Mock shipping outcome lives in a `ConcurrentHashMap` (DELAY across restart becomes SUCCESS). No cancel-shipment compensation. Amount is `int` IDR, not `Money`. Courier hardcoded to JNE.

## Why we need it now

The orchestrator already reserves and pays. The next remote write in the checkout diagram is CreateShipment. Promotion/notification wait until this step exists.

## Alternatives and trade-off

- **Kafka CreateShipment:** plan’s final picture. REST matches today’s payment hop; outbox+CDC already publish `order.placed`.
- **Quote then pay:** extra round trip. Quote is GET for learning; checkout does not pick a rate yet.
- **Keep lastStep PAID:** hides that shipping ran.

## Where it lives

- `services/shipping-service` — rates, create, get; port 8088
- Order — `ShippingClient`, `X-Mock-Shipping`, saga `SHIPPED`
- Prometheus scrape 8088; CI job; parent module
- Gateway: **no** `/shipping` route

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\shipping-service
.\mvnw.cmd test
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest,RestShippingClientTest,SagaTest"
```

With inventory + payment + shipping + order up, checkout `X-Mock-Shipping: FAILURE` must return `FAILED`, restore stock, and leave saga `COMPENSATED`. `GET /orders/{id}/saga` after a happy path shows `lastStep=SHIPPED`.

## Questions

1. Why is CreateShipment *after* payment, not before?
2. Why compensate stock when the courier says no, even though money already moved?
3. Why is the rate table a mock list instead of a real courier API?
