!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Databases per service](../concepts/databases-per-service.md).

# M3 — MongoDB adapter (hexagon payoff)

## What it is

The outbound adapter changed from a `HashMap` to MongoDB. The **port** (`ProductRepository`) stayed the same, so `Product`, `Sku`, `Money`, and `ProductService` did not change.

Mongo stores a product as one document. Nested SKUs live inside that document, not in a separate collection. Money is stored as **integer minor units + currency code**, not as a decimal string or a `double`.

```json
{
  "_id": "UUID",
  "name": "Ceramic mug",
  "skus": [{ "code": "MUG-RED", "amountMinor": 2500000, "currency": "IDR" }]
}
```

`25000.00 IDR` → `amountMinor: 2500000` because IDR has two ISO fraction digits.

## Why we need it now

M1 used memory so we could learn the hexagon without Docker. Data died when the process stopped. A real catalog needs a database.

Catalog uses MongoDB (not PostgreSQL) because product attributes will differ by category later (a shirt has sizes, a laptop has RAM). A document can hold that shape without a new column per attribute. PostgreSQL JSONB could do this too; we pick Mongo so the marketplace is **polyglot** on purpose. Inventory and orders will use PostgreSQL when we need ACID.

## Alternatives and trade-off

- **Keep the HashMap:** no Docker, no persistence. Fine for unit tests, useless as a service.
- **JPA + PostgreSQL here:** one database type for the whole system. Simpler ops, worse fit for flexible product attributes, and we would not learn a second adapter.
- **Spring Data `MongoRepository<Product, UUID>` as the port:** fewer classes, but then `domain.Product` would need Spring Data annotations. The hexagon would leak.
- **Decimal string in Mongo:** readable in Compass, but `SUM` and comparisons are worse, and Redis/Avro later cannot share that format. Integer minor units are the same shape everywhere.

`mvn test` does **not** start Mongo. HTTP tests are `@WebMvcTest` (controller + validation only). Persistence is checked by running Compose + the app. A Testcontainers test against a real Mongo comes in the next milestone.

## Where it lives

Changed (adapter + ops only):

- `adapter/out/persistence/ProductDocument.java` — Mongo shape + mapping
- `adapter/out/persistence/MongoProductRepository.java` — implements the port
- `compose.yaml` — MongoDB 8 on port 27017
- `application.yml` — `spring.mongodb.uri`, UUID `standard`

Removed: `adapter/out/memory/InMemoryProductRepository.java`

Unchanged: `domain/`, `application/`, `adapter/in/web/` (except the web test no longer boots a full context)

## Verify

```powershell
docker compose up -d
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Create a product, **stop the app**, start it again, GET the same id. The document should still be there.

```powershell
# after POST, copy the id, stop the app, start it, then:
curl.exe -s http://localhost:8080/api/v1/products/<id>
```

In Mongo:

```powershell
docker compose exec mongodb mongosh catalog --quiet --eval "db.products.find().pretty()"
```

Look for `amountMinor: 2500000`, not `25000.00`.

## Questions

1. Which packages had to change for this swap, and which were forbidden to change?
2. Why is the price stored as `amountMinor` rather than `"25000.00"`?
3. Why did `ProductControllerTest` switch from `@SpringBootTest` to `@WebMvcTest`?
