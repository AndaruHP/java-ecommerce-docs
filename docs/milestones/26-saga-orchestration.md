!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Saga orchestration](../concepts/saga-orchestration.md).

# M26 — Saga orchestration (order + payment mock)

## What it is

Checkout now has two remote writes that must not leave stock reserved forever: **reserve** then **pay**. If pay fails, inventory must get the units back. That pair is a **saga**. We **orchestrate** it in `order-service` (one brain), not as a dance of events between inventory and payment.

```
POST /orders  (customer JWT, Idempotency-Key, optional X-Mock-Payment)
  cart.get → inventory.reserve → persist PENDING_PAYMENT + outbox
  → payment.charge (machine JWT ROLE_service)
       SUCCESS  → webhook + sync apply → PAID, clear cart
       FAILURE  → webhook + sync apply → release stock → FAILED
       DELAY    → 201 PENDING_PAYMENT; ~2s later webhook SUCCEEDED → PAID
```

`payment-service` (port **8087**) is an in-memory mock. No Postgres, no gateway route (customers never call it). Outcomes are the checkout header `X-Mock-Payment`: `SUCCESS` (default), `FAILURE`, `DELAY`. Replay: `POST /api/1.0/payments/{id}/replay` resends the webhook (409 while still `PENDING`).

The webhook is `POST /api/1.0/orders/payments/webhook` with shared secret `X-Webhook-Secret` (`payment.webhook-secret`, default `local-payment-secret`). Payment talks to order **:8082** directly. Duplicate apply is a no-op unless status is still `PENDING_PAYMENT`.

If `charge` throws, order compensates immediately (`release` + `FAILED`) so stock is not stuck until M27 timeouts.

## Why we need it now

M12 reserve-without-rollback was the honest lie. M25 made checkout one seller / one SKU so this saga has a single line to undo. Tracking table, `GET /orders/{id}/saga`, and timeouts are **M27**.

## Alternatives and trade-off

- **Choreography (events only):** more moving parts for a mock PSP. Orchestrator is one stack trace.
- **New Keycloak client for the webhook:** heavier than a local shared secret for a mock.
- **Money VO on the charge:** order is still sku+qty; a fake amount teaches nothing yet.
- **Leave stock reserved when payment is down:** needs M27 timeout. We compensate now.

**Ceiling:** `applyPayment` is `synchronized` on one JVM. Two order instances would need a versioned saga row (M27). DELAY uses a virtual thread `sleep`, not a durable scheduler.

## Where it lives

- `services/payment-service` — hexagon, in-memory payments, port 8087
- Order — `status`, Flyway V4, `PaymentClient`, webhook
- Inventory — `POST /stock/{sku}/release` (`ROLE_service`)
- Prometheus scrape 8087; CI job `payment-service`; parent module
- Gateway: **no** `/payments` route

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\payment-service
.\mvnw.cmd test
cd ..\inventory-service
.\mvnw.cmd test "-Dtest=StockItemTest,StockControllerTest"
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest,PaymentWebhookControllerTest,RestPaymentClientTest,RestInventoryClientTest"
```

With inventory + payment + order up, a cart checkout with `X-Mock-Payment: FAILURE` must return `FAILED` and restore stock. Replay of a `SUCCEEDED` payment must not reserve or release again.

## Questions

1. Why is the orchestrator order-service, not payment-service?
2. Why a shared webhook secret instead of a JWT on the webhook?
3. Why compensate immediately when charge throws, instead of waiting for a timeout?
