!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Optimistic locking](../concepts/optimistic-locking.md).

# M10 — Optimistic locking (stock version)

## What it is

Two requests can `GET` available `10` and both `reserve(1)`. Without a guard, both write `9`. One mug is sold twice. That is a **lost update**.

Optimistic locking adds a `version` column. Every successful `UPDATE` increments it. The SQL Hibernate runs looks like:

```sql
UPDATE stock_items
   SET available = 9, version = 1
 WHERE sku = 'MUG-RED' AND version = 0
```

If another transaction already moved `version` to `1`, this statement updates **zero rows**. Hibernate throws; Spring wraps it as `OptimisticLockingFailureException`; HTTP is **409** with title `Concurrent Update` (different from `Insufficient Stock`).

`@Version` lives on `StockItemEntity`, not on `StockItem`. Version is how the **table** detects a stale write. `reserve()` in the domain still only subtracts `available`.

`JpaStockRepository.save` loads the row (so Hibernate sees the current version), copies `available` from the domain object, then saves. Building a new entity from the domain every time would reset version to `0` and break the guard.

Schema change is **`V2__add_stock_item_version.sql`**, not an edit of `V1`. Flyway already ran V1; changing that file would fail checksum validation.

## Why we need it now

Inventory will be called by order-service. Two checkouts of the last mug must not both succeed. Pessimistic `SELECT FOR UPDATE` also works; it holds a row lock for the whole transaction. Optimistic assumes conflicts are rare (true for most SKUs) and fails the loser instead of making every reserve wait.

## Alternatives and trade-off

- **Do nothing:** last write wins. Oversell.
- **Pessimistic lock (`@Lock(PESSIMISTIC_WRITE)`):** simpler mental model, worse under load. Use later if a hot SKU conflicts constantly.
- **Version field on `StockItem`:** the domain would carry a persistence token. We keep it on the entity and re-load on save.
- **Retry inside `StockService`:** hides 409 from the client. Fine later; this milestone makes the conflict visible.

`mvn test` now starts Postgres via Testcontainers for `StockOptimisticLockIT` (same idea as catalog’s Mongo IT). Flyway V1+V2 run inside that container.

## Where it lives

Changed (adapter + migration only):

- `StockItemEntity` — `@Version long version`
- `JpaStockRepository.save` — load, then `replaceAvailable`
- `V2__add_stock_item_version.sql`
- `InventoryExceptionHandler` — 409 Concurrent Update
- `StockOptimisticLockIT`

Unchanged: `domain/StockItem`, `StockService` method bodies, HTTP paths.

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

V2 runs once against Compose Postgres (the volume already has V1). Then:

```powershell
docker compose exec postgres psql -U inventory -d inventory -c "\d stock_items"
docker compose exec postgres psql -U inventory -d inventory -c "SELECT * FROM flyway_schema_history;"
```

`stock_items` should have `version`. History should list V1 and V2.

PUT 10, reserve 1, `SELECT sku, available, version FROM stock_items;` — `available` 9, `version` at least 1.

Restart the app: Flyway “up to date”, no second V2.

## Questions

1. Why is `version` on `StockItemEntity` and not on `StockItem`?
2. Why is a lost update a `409 Concurrent Update` rather than `400`?
3. Why add `V2` instead of adding the column to `V1__create_stock_items.sql`?
