!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Databases per service](../concepts/databases-per-service.md).

# M9 — Flyway (inventory schema)

## What it is

Flyway owns the **PostgreSQL schema** as versioned SQL files in git. On startup, before Hibernate, it runs any script that has not yet been recorded in `flyway_schema_history`.

This milestone has one script:

`src/main/resources/db/migration/V1__create_stock_items.sql`

The name is a Flyway contract: `V<version>__<description>.sql` (two underscores). Version `1` runs once. Change the table later by adding `V2__...`, never by editing `V1` after it has run.

Hibernate no longer creates tables. `spring.jpa.hibernate.ddl-auto` is **`validate`**: compare `StockItemEntity` to the live table, refuse to start if they disagree.

Spring Boot 4 needs both:

- `spring-boot-starter-flyway` — auto-config (`Flyway.migrate()` on startup)
- `flyway-database-postgresql` — Postgres dialect (the starter alone covers in-memory DBs)

Domain, application, and HTTP adapters do not change. Schema is persistence, so it lives next to the JPA adapter as resources, not in `domain/`.

## Why we need it now

`ddl-auto: update` was the M8 shortcut: Hibernate guessed `CREATE TABLE` from annotations. That guess only **adds**. It does not rename a column, drop one, or move data. Two laptops can drift. Production cannot review a `CREATE` that happens inside the JVM.

Flyway makes the SQL a code review. `validate` is the other half: if someone changes `@Column(length = 64)` to `128` without a `V2`, the app fails at boot instead of writing a row that no longer fits.

## Alternatives and trade-off

- **Keep `ddl-auto: update`:** no extra dependency, schema is invisible and not reversible.
- **`ddl-auto: none` without Flyway:** you create tables by hand. Fine for a toy, not for a second environment.
- **Liquibase:** richer XML/YAML changelogs. Flyway SQL is enough and matches how Postgres is actually administered.
- **`baseline-on-migrate`:** tells Flyway “this existing DB is already at version 1.” Useful for a legacy database. We wipe the inventory volume once instead, so history starts clean.

Do not mix Hibernate `update` with Flyway. Two owners of the same tables.

## Where it lives

Changed:

- `services/inventory-service/src/main/resources/db/migration/V1__create_stock_items.sql`
- `pom.xml` — Flyway starter + Postgres module
- `application.yml` — `ddl-auto: validate`

Unchanged: `domain/`, `application/`, `adapter/in/web/`, `StockItemEntity` mapping.

## Verify

The Compose volume `inventory_pg` was created by Hibernate in M8. Flyway will try `CREATE TABLE` and fail if that table already exists with no `flyway_schema_history`. Recreate **only** the inventory volume (do not `-v` the whole compose — that also wipes Mongo):

```powershell
docker compose stop postgres
docker volume rm java-ecommerce_inventory_pg
docker compose up -d postgres
```

Wait until `docker compose ps` shows postgres healthy, then:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Startup log should contain Flyway migrating to version 1, then Hibernate validating. PUT a SKU, then:

```powershell
docker compose exec postgres psql -U inventory -d inventory -c "SELECT * FROM flyway_schema_history;"
docker compose exec postgres psql -U inventory -d inventory -c "SELECT * FROM stock_items;"
```

`flyway_schema_history` should have one row, version `1`, script `V1__create_stock_items.sql`. Restart the app: Flyway should **not** run V1 again.

Mismatch check (optional): change `StockItemEntity` column length, start the app, watch `validate` fail, revert.

## Questions

1. Why is editing `V1__create_stock_items.sql` after it has run the wrong fix for a bad column?
2. What does `ddl-auto: validate` catch that Flyway alone does not?
3. Why wipe `inventory_pg` once instead of turning on `baseline-on-migrate`?
