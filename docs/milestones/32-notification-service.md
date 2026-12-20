!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Notification service](../services/notification.md).

# M32 — notification-service

## What it is

A paid-and-shipped checkout is **news**, not another write hop in the saga. After the saga reaches `COMPLETED`, order enqueues `order.order.confirmed.v1`. Notification listens, sends one email, and keeps a delivery log.

`notification-service` (port **8090**) is in-memory: hexagonal, JWT `ROLE_service` for the log, no gateway route. Mail goes to **Mailpit** (SMTP 1025, UI 8025), not a real ISP.

```
saga COMPLETED
  INSERT outbox topic=order.order.confirmed.v1  JSON {orderId, sku, quantity, voucherCode}
        │
        ▼  Debezium EventRouter  route.by.field=topic
  Kafka  order.order.confirmed.v1
        │
        ▼  notification-service
  SMTP Mailpit   to buyer@marketplace.local
  GET /api/1.0/notifications/deliveries/{orderId}
```

`order.placed` stays Confluent Avro. Confirmed is **JSON bytes** in the same BYTEA outbox — two event types, two encodings, one table. Duplicate Kafka messages for the same `orderId` send mail once.

EventRouter used to hardcode the destination topic to `order.order.placed.v1`. It now uses the outbox `topic` column (`$${routedByValue}` so Connect does not eat the `${}`).

**Ceiling:** buyer email is a config constant (orders have no buyer yet). No DLT. Delivery log dies on restart. Confirmed is written after shipping, in a second transaction — if that insert fails, the order is already `PAID`.

## Why we need it now

Checkout’s remote writes are done. The next learner-visible effect is “the shop emailed me.” Review (M33) also needs a completed order; this event is the fan-out that says so.

## Alternatives and trade-off

- **Avro confirmed:** consistent with M28, extra `.avsc` for a four-field mail payload.
- **Send mail in order-service:** couples SMTP to checkout latency.
- **Keep EventRouter hardcoded:** second topic never leaves Connect.

## Where it lives

- `services/notification-service` — Kafka listener, Mailpit, delivery log; port 8090
- Order — `orderConfirmed` outbox JSON after `SHIPPED`
- `deploy/debezium/orders-outbox.json` — route by `topic`
- `compose.yaml` — Mailpit 8025/1025
- Prometheus scrape 8090; CI job; parent module
- Gateway: **no** `/notifications` route

## Verify

```powershell
docker compose up -d mailpit
docker compose up -d --force-recreate connect-init
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\notification-service
.\mvnw.cmd test
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderPlacedPublisherIT"
```

Happy-path checkout should show one message in Mailpit `http://localhost:8025`. Kafka UI should list `order.order.confirmed.v1` as JSON and `order.order.placed.v1` as Avro. Failed payment must not send mail.

## Questions

1. Why is confirmed JSON while placed is Avro?
2. Why is the email *after* the saga completes, not inside `place`’s first transaction?
3. What breaks if EventRouter still hardcodes `order.order.placed.v1`?
