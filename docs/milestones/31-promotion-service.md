!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Promotion service](../services/promotion.md).

# M31 — promotion-service

## What it is

Checkout can now **hold a voucher quota** before money moves. That is a saga step after stock, not a coupon field the shopper types into payment.

`promotion-service` (port **8089**) is an in-memory mock, same shape as payment and shipping: hexagonal, JWT `ROLE_service`, no gateway route. Seed voucher **SAVE10** (10% off, remaining 100).

```
POST /api/1.0/promotions/reservations          {orderId, code}
     known + remaining > 0 → 201 {orderId, code, percentOff}
     unknown / exhausted     → 409 Voucher Rejected

POST /api/1.0/promotions/reservations/{orderId}/release
     204 — quota returns; missing reservation is a no-op
```

Order header `X-Voucher` is optional. Blank skips the hop. After `inventory.reserve`, order calls promotion, then persists the row (`voucher_code`) and starts the saga. Last step is **VOUCHER** when a code was reserved, else **RESERVED**. Payment and shipping follow as before.

Unknown or exhausted code: release stock, **no order row**, HTTP 409. Payment/shipping failure and timeout: release stock **and** voucher, order `FAILED`. Happy path does not release — the quota stays consumed.

Duplicate reserve for the same `orderId` returns the first reservation (idempotent hold).

**Ceiling:** in-memory (quota dies on restart). Percent is not applied to money yet — orders still have no price. No public “list vouchers” API.

## Why we need it now

The orchestrator already reserves stock, charges, and ships. A voucher is another remote write that must compensate with stock. Notification and review wait until checkout’s write hops are honest.

## Alternatives and trade-off

- **Apply percent at payment:** needs Money on the order. M34 ledger can use `percentOff` later.
- **Reserve after persist:** leaves an order row for a bad code. The 409 path should look like inventory reject.
- **Kafka ReserveVoucher:** REST matches today’s payment/shipping hops.

## Where it lives

- `services/promotion-service` — reserve, release; port 8089; seed SAVE10
- Order — `PromotionClient`, `X-Voucher`, Flyway `V7 voucher_code`, saga `VOUCHER`
- Prometheus scrape 8089; CI job; parent module
- Gateway: **no** `/promotions` route

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\promotion-service
.\mvnw.cmd test
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest,RestPromotionClientTest,SagaTest,OrderTest"
```

With inventory + promotion + payment + shipping + order up, checkout `X-Voucher: SAVE10` must succeed and leave saga `lastStep=SHIPPED`. `X-Voucher: NOPE` must 409, restore stock, and create no order.

## Questions

1. Why reserve the voucher *after* stock and *before* payment?
2. Why is a bad code a 409 with no order row, unlike a failed courier after pay?
3. Why is SAVE10 10% off if the order still has no money?
