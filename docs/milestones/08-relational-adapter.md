!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Databases per service](../concepts/databases-per-service.md).

# M8 — Relational adapter (inventory-service)

## What it is

A **second service**, `inventory-service`, owns stock per SKU. Catalog stays on MongoDB. Inventory uses **PostgreSQL + Spring Data JPA**.

That is the polyglot point from M3: document store for products, relational store for a number that must not go negative.

Hexagon is the same shape as catalog:

```
  HTTP  -->  StockController  -->  StockService  -->  StockRepository (port)
             (inbound adapter)     (application)         ^
                                                         |
                                         JpaStockRepository
                                         (outbound adapter)
                                               |
                                    SpringDataStockItemRepository
                                    + StockItemEntity
```

`StockItem` is plain Java. `reserve(n)` subtracts from `available` or throws `InsufficientStockException`. The JPA entity is a separate type in the adapter, mapped in `from` / `toDomain`, same idea as `ProductDocument`.

Spring Data’s `JpaRepository<StockItemEntity, String>` lives **inside** the adapter. The port is still `save` / `findBySku` on `StockItem`. Domain does not import `jakarta.persistence`.

Hibernate creates the table. `spring.jpa.hibernate.ddl-auto: update` is **on purpose**. There is no Flyway yet.

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/inventory
  jpa:
    hibernate:
      ddl-auto: update
```

## Why we need it now

Catalog cannot be the source of truth for stock. Two HTTP processes will later call inventory when an order is placed. Stock is a row with a count, not a nested field on a product document.

PostgreSQL (not Mongo) because reserve is “read the number, subtract, write it back.” That wants a row lock / transaction, which JPA maps cleanly. `ddl-auto` lets us learn JPA without also learning migrations.

CI now has a second job (`inventory-service`) because there is still **no parent POM**. Each service has its own `pom.xml` and `mvnw`. That duplication is the pain a later milestone removes.

## Alternatives and trade-off

- **Stock column on the catalog product:** one database, no second service. Catalog would own a number that orders need to change, and Mongo is the wrong tool for “do not sell the last mug twice.”
- **`JpaRepository<StockItem, String>` as the port:** fewer classes, but then `StockItem` needs `@Entity`. The hexagon would leak, same trap as `MongoRepository<Product, UUID>`.
- **In-memory adapter first, JPA later:** we already did that dance for catalog. Inventory’s lesson *is* the relational adapter.
- **Flyway on day one:** the right production default. We would not see what `ddl-auto` actually does, or why it is a bad long-term schema owner.
- **Shared parent POM now:** would hide the copy-paste. Leave it until both POMs hurt.

No foreign key from `stock_items.sku` to catalog. Different process, different database. SKU code is a shared *string*, not a shared table.

`mvn test` does **not** start Postgres. HTTP tests are `@WebMvcTest`. Persistence is checked by running Compose + the app. A Testcontainers IT against real Postgres can come later, same as catalog M4.

## Where it lives

```
services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/
  domain/           StockItem, InsufficientStockException
  application/      StockService, StockNotFoundException
    port/           StockRepository
  adapter/
    in/web/         StockController, JSON DTOs, exception handler
    out/persistence/ StockItemEntity, Spring Data repo, JpaStockRepository
```

Also: `compose.yaml` (Postgres 17 on 5432), `application.yml` (`ddl-auto: update`, port **8081**), CI job `inventory-service`.

Unchanged: catalog-service domain and Mongo adapter.

## Verify

```powershell
docker compose up -d
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

In another terminal:

```powershell
# set stock
curl.exe -s -X PUT -H "Content-Type: application/json" -d "{\"available\":10}" http://localhost:8081/api/1.0/stock/MUG-RED

# read
curl.exe -s http://localhost:8081/api/1.0/stock/MUG-RED

# reserve 2 -> available 8
curl.exe -s -X POST -H "Content-Type: application/json" -d "{\"quantity\":2}" http://localhost:8081/api/1.0/stock/MUG-RED/reserve

# too many -> 409
curl.exe -s -D - -X POST -H "Content-Type: application/json" -d "{\"quantity\":99}" http://localhost:8081/api/1.0/stock/MUG-RED/reserve

# missing sku -> 404
curl.exe -s -D - http://localhost:8081/api/1.0/stock/NOPE
```

Stop the app, start it again, GET `MUG-RED`. The row should still be there.

```powershell
docker compose exec postgres psql -U inventory -d inventory -c "SELECT * FROM stock_items;"
```

Hibernate created `stock_items`. There is no `db/migration` folder.

`domain` must have zero `import org.springframework` and zero `jakarta.persistence`.

## Questions

1. Why is `StockItemEntity` a different type from `StockItem`?
2. Why is there no foreign key from inventory to catalog?
3. What does `ddl-auto: update` do that a SQL migration file would do better?
