!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Transactional outbox](../concepts/transactional-outbox.md).

# M19 — Transactional outbox (poller)

## What it is

M18 saved the order, then called Kafka. Those are two systems. If Kafka is down after `orders.save`, the HTTP order exists and stock is reserved, but there is no `order.order.placed.v1`. That is the **dual-write** problem.

The outbox puts the event in **the same Postgres transaction** as the order row. A poller later copies unpublished rows to Kafka and sets `published_at`.

```
POST /orders → reserve HTTP (not in this TX)
            → BEGIN
                 INSERT orders
                 INSERT outbox   (topic, key, JSON payload, published_at NULL)
               COMMIT
            → @Scheduled poller
                 SELECT … FOR UPDATE SKIP LOCKED
                 KafkaTemplate.send
                 SET published_at = now()
```

Order-service now has its own database `orders` on the same Postgres server (same pattern as identity). HashMap storage is gone: an in-memory map cannot share a transaction with Kafka.

`SKIP LOCKED` lets two poller threads skip rows another worker already locked, instead of waiting.

**Ceiling:** the poller still talks to Kafka **inside** the row lock (I/O while holding a DB connection). If `send` succeeds and `published_at` fails to commit, Kafka gets a duplicate — inbox is **M20**. Debezium (**M29**) reads the WAL and drops the poller. HTTP reserve is still a different database; a crash after reserve and before COMMIT is a later saga problem.

## Why we need it now

You felt M18’s ceiling: save then publish is not atomic. The outbox is the smallest guarantee that “order exists ⇒ event will be published.”

## Alternatives and trade-off

- **Keep dual-write:** simpler, events vanish whenever Kafka blips.
- **Kafka transactions:** cover Kafka only, not Postgres.
- **Write to Kafka first, then DB:** if the DB write fails you published a phantom order.
- **Debezium now:** correct long-term, extra Connect cluster before the poller is understood.

`docker-entrypoint-initdb.d` runs **only on an empty volume**. If `inventory_pg` already exists, create the `orders` user/database once (see Verify).

## Where it lives

- Flyway `V1__orders_and_outbox.sql` — `orders` + `outbox`
- `Outbox` port + `JpaOutbox` (`FOR UPDATE SKIP LOCKED`)
- `OutboxOrderEventPublisher` — enqueue JSON, does not call Kafka
- `OutboxPoller` — `@Scheduled` every 500ms
- `OrderService.place` — HTTP reserve **outside** the TX; save + enqueue inside `TransactionTemplate`
- `deploy/postgres/init.sql` — `CREATE USER/DATABASE orders`

Producer value serializer is now `StringSerializer`: the payload is already JSON in the table.

## Verify

```powershell
docker compose exec postgres psql -U inventory -d postgres -c "CREATE USER orders WITH PASSWORD 'orders';"
docker compose exec postgres psql -U inventory -d postgres -c "CREATE DATABASE orders OWNER orders;"
```

Ignore errors if they already exist.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
```

With Kafka + order-service running, place an order. Row lands in `outbox` immediately; Kafka UI shows the topic after the next poll (≤ 500ms).

```powershell
docker compose exec postgres psql -U orders -d orders -c "SELECT id, topic, published_at IS NULL AS pending FROM outbox;"
```

## Questions

1. Why is inventory `reserve` *outside* the order/outbox transaction?
2. What does `FOR UPDATE SKIP LOCKED` prevent that a plain `SELECT` would not?
3. After the poller `send`s, why can the same JSON still appear twice on the topic?
