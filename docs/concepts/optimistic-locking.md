# Optimistic locking

Read first: [Databases per service](databases-per-service.md).

## The problem

Two checkouts can reserve the last units of the same SKU at the same time. Both reads see `available = 5`. Both write `available = 4`. One decrement is lost. The shop has sold more than it had.

A **lost update** is that overwrite. Locking the row for the whole request is one defense. Checking a version at write time is another.

## The idea

**Optimistic locking** assumes conflicts are uncommon. Each row carries a version. A write succeeds only if the version is still the one that was read. If another write already incremented the version, the stale write updates zero rows and fails.

The loser can retry the whole operation. The database does not silently keep the last writer.

## Role in this project

Inventory stock rows have a `version` column. The JPA entity marks it with `@Version`. Domain `StockItem` does not carry the version. The version is a persistence concern.

A conflict becomes HTTP `409` with title `Concurrent Update`. Not enough stock is a different `409`, `Insufficient Stock`.

## How it works here

1. Reserve loads the stock row, including its current version.
2. Domain code decrements `available` if the quantity fits.
3. Save writes `available` only where `sku` and `version` still match, then increments version.
4. If another reserve won the race, Hibernate reports an optimistic lock failure.
5. Inventory maps that failure to `409`. It does not retry internally.

```mermaid
flowchart TD
  Read[Read stock version 3] --> Write[Update where version is 3]
  Write -->|row updated| Ok[Version becomes 4]
  Write -->|zero rows| Conflict[409 Concurrent Update]
```

## Important code

```java
@Version
@Column(nullable = false)
private long version;
```

The repository loads the existing entity before save. That load is load-bearing. Building a fresh entity from the domain object would reset version to 0 and break the check:

```java
public StockItem save(StockItem item) {
	var entity = spring.findById(item.sku()).orElseGet(() -> StockItemEntity.from(item));
	entity.replaceAvailable(item.available());
	return spring.save(entity).toDomain();
}
```

Order-service treats inventory `4xx` as a business rejection and does not retry it. A concurrent-update `409` fails that checkout attempt. The client must retry the order with the same idempotency key only if the first attempt did not create an order.

## Trade-offs

Optimistic locking avoids holding a database lock while the request thinks. Under a flash sale on one SKU, many requests fail with `409`. That is expected contention, not a crash.

The ceiling: inventory does not retry the conflict. Reserve is also not idempotent, so a blind HTTP retry of reserve is a different hazard from the version check.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/out/persistence/StockItemEntity.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/out/persistence/JpaStockRepository.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/web/InventoryExceptionHandler.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/application/StockService.java
-->
