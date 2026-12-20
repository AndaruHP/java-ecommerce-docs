!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Idempotency](../concepts/idempotency.md).

# M20 — Idempotency

## What it is

Kafka is **at-least-once**. The M19 poller can also publish twice if `send` succeeds and `published_at` does not commit. Double-clicks retry `POST /orders`. Three different duplicates, one idea: **the side effect runs once**.

```
Client  Idempotency-Key: abc
   POST /orders  ──►  key abc already stored? return that order (no second reserve)
                      else reserve + INSERT orders + outbox + idempotency_keys

Poller ──► Kafka (enable.idempotence=true, acks=all)
                ──► inventory inbox INSERT event_id PK
                     duplicate PK → skip
```

**HTTP:** `Idempotency-Key` (Stripe-style) is required on place. Same key returns the same order and does not call inventory again.

**Inbox:** inventory table `inbox(event_id PK)`. First delivery inserts; the second hits the PK and is ignored. The in-memory `Set` from M18 is gone.

**Producer:** `enable.idempotence=true` and `acks=all` so the broker dedupes retried produce requests for the same producer session. That is **not** the same as inbox: broker idempotence dies when the poller process restarts; inbox is our table.

**Ceiling:** reserve is still outside the order TX — a crash after reserve and before COMMIT, then a **new** key, can reserve twice (saga later). Inbox does not call `stock.reserve`. Retry/DLT is **M21**.

## Why we need it now

M19 closed “event lost.” This milestone closes “event or click twice.” Without it, a replayed `order.order.placed.v1` would look like a new order to any later consumer that actually mutates stock.

## Alternatives and trade-off

- **Kafka exactly-once (EOS):** does not cover our Postgres writes.
- **Optional Idempotency-Key:** easier for curl, double-submit still creates two orders.
- **Dedupe only in memory:** lost on restart, which is when Kafka redelivers.
- **Shared inbox library:** wait until three services copy the same 20 lines (plan: `messaging-support` later).

## Where it lives

- `idempotency_keys` (order Flyway V2) + `IdempotencyStore`
- `inbox` (inventory Flyway V3) + `Inbox`
- `OrderController` header `Idempotency-Key`
- `spring.kafka.producer.acks: all` and `enable.idempotence: true`

## Verify

DB `orders` was created on the live Postgres during this milestone. Inventory already had its database.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
cd ..\inventory-service
.\mvnw.cmd test
```

Place twice with the same header; one order id, one inbox row:

```powershell
curl.exe -s -D - -H "Authorization: Bearer <alice>" -H "Idempotency-Key: click-1" -H "Content-Type: application/json" --data "{\"sku\":\"MUG-RED\",\"quantity\":1}" http://localhost:8080/api/1.0/orders
```

## Questions

1. Why doesn’t Kafka `enable.idempotence` replace the inbox table?
2. Why is `Idempotency-Key` on the HTTP request, not generated inside order-service?
3. If the same Kafka record is delivered twice, what must *not* happen in inventory?
