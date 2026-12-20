!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Saga tracking](../concepts/saga-tracking.md).

# M27 — Saga tracking and timeouts

## What it is

M26 compensated **during** the checkout request (or when the webhook arrived). If payment stays `PENDING` forever — process crash, DELAY webhook lost — stock stayed reserved. This milestone adds a **row that remembers the process**, an HTTP window into it, and a **deadline**.

```
sagas (order_id PK, status, last_step, version, started_at, deadline_at)

POST /orders  →  INSERT saga RUNNING / RESERVED, deadline = now + saga.timeout (10s)
GET  /orders/{id}/saga  →  that row
poller every saga.poll-delay-ms (1s):
    RUNNING and deadline_at <= now  →  release stock, order FAILED, saga TIMED_OUT
```

Status is the process, not the order:

| saga.status | last_step | meaning |
|---|---|---|
| RUNNING | RESERVED | waiting for payment |
| COMPLETED | PAID | charge succeeded |
| COMPENSATED | RELEASED | charge failed (or threw) |
| TIMED_OUT | RELEASED | deadline hit first |

`GET /orders/{id}` still returns `PENDING_PAYMENT | PAID | FAILED`. The saga is the extra timeline.

`@Version` on the saga row is the same idea as inventory M10: two writers (webhook vs timeout, or two JVMs) cannot both think they own `RUNNING`. This process still also `synchronized` on `OrderService` (one JVM). Two order instances need that version; the column is there so the next replica is not a schema change.

**Ceiling:** DELAY is 2s, timeout is 10s, so a healthy payment wins. To see timeout: `X-Mock-Payment: DELAY` then **stop payment-service** before 10s so the webhook never comes.

## Why we need it now

A saga without a deadline is a leak. Tracking without timeout is a dashboard that cannot act. M28 is Avro; the process must be inspectable before we change event shapes.

## Alternatives and trade-off

- **Timeout in payment-service:** the PSP mock already “knows” DELAY. Real PSPs do not expire *our* stock; we must.
- **Only `order.status`:** cannot tell FAILED-from-charge vs FAILED-from-timeout; no deadline.
- **Step table (one row per reserve/charge/release):** more honest for M30 shipping. One row is enough for three steps.
- **Claim RUNNING→APPLYING before release:** safer across two JVMs if the side effect is not transactional with the version bump. ponytail: save saga after the side effect; `@Version` still fails the second writer *after* a possible double-release. One JVM + `synchronized` is the local story.

## Where it lives

- Flyway `V5__sagas.sql`
- `Saga` domain, `SagaRepository`, `JpaSagaRepository` (`@Version`)
- `OrderService.expireDue` + `SagaTimeoutJob`
- `GET /api/1.0/orders/{id}/saga`
- `saga.timeout` / `saga.poll-delay-ms`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest,SagaTest"
```

Checkout with `DELAY`, then `GET /api/1.0/orders/{id}/saga` should be `RUNNING`. After a successful webhook it becomes `COMPLETED`. Kill payment during DELAY and wait past 10s: order `FAILED`, saga `TIMED_OUT`, stock restored.

## Questions

1. Why is the deadline on the saga row, not a sleep in the checkout thread?
2. Why can `order.status=FAILED` pair with either `COMPENSATED` or `TIMED_OUT`?
3. What happens if the DELAY webhook arrives *after* the poller has already timed out?
