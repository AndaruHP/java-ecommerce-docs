!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Alice reviews the product](../journeys/alice-reviews-the-product.md).

# M33 — review-service

## What it is

A mug review is only honest if the writer **bought that mug**. Checkout now stamps `buyer_id` from the JWT `sub`. After the saga completes, `order.order.confirmed.v1` carries that buyer. Review-service remembers the purchase and allows one review per order.

`review-service` (port **8092**) stores reviews in MongoDB collection `reviews` (database `reviews`). Purchase eligibility is in-memory.

```
POST /api/1.0/reviews   {orderId, rating 1..5, comment}   ROLE_customer
     eligible + same buyer + first review → 201
     not a completed purchase / wrong buyer / duplicate → 409

GET  /api/1.0/reviews?sku=MUG-RED   public
```

Gateway proxies `/api/1.0/reviews`. Confirmed JSON gained `buyerId` (notification ignores it except to parse).

**Ceiling:** eligibility dies on restart (Kafka group already committed). No moderation. Rating is int, not Money. GET is unauthenticated.

## Why we need it now

Catalog is public. Trust needs “this buyer completed this SKU.” The confirmed event is the fan-out that says so; JWT `sub` is the buyer we did not have until this milestone.

## Alternatives and trade-off

- **GET order-service from review:** extra machine auth, review depends on order uptime.
- **Store purchases in Mongo:** survives restart. In-memory matches payment/shipping mocks for the eligibility side.
- **preferred_username as buyer:** display name, not a stable id. `sub` is.

## Where it lives

- `services/review-service` — Mongo reviews, Kafka confirmed, port 8092
- Order — `buyer_id` Flyway V8, JWT `sub`, confirmed JSON `buyerId`
- Gateway `/reviews`; Prometheus 8092; CI; parent module

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\review-service
.\mvnw.cmd test
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest,OrderTest"
cd ..\gateway
.\mvnw.cmd test "-Dtest=GatewayRoutingTest"
```

After a happy-path checkout, POST a review with the same customer token must 201. A different user must 409. `GET /api/1.0/reviews?sku=MUG-RED` through the gateway lists it.

## Questions

1. Why is eligibility the confirmed event instead of `GET /orders/{id}`?
2. Why `sub` and not `preferred_username`?
3. Why can GET be public when POST is not?
