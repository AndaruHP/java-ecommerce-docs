!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Hexagonal architecture](../concepts/hexagonal-architecture.md).

# M1 — Hexagonal architecture (and Money)

## What it is

Hexagonal architecture (ports and adapters) puts **business rules in the center**. The domain does not know about Spring, HTTP, JSON, or databases. It talks to the outside world through **ports** (interfaces the core owns). The outside world plugs in through **adapters**.

- **Inbound adapter** — something that *calls* the application. Here: `ProductController` (HTTP).
- **Outbound adapter** — something the application *calls*. Here: `InMemoryProductRepository` (a `HashMap`).

```
  HTTP  -->  ProductController  -->  ProductService  -->  ProductRepository (port)
             (inbound adapter)       (application)         ^
                                                           |
                                           InMemoryProductRepository
                                           (outbound adapter)
```

The domain (`Product`, `Sku`, `Money`) is plain Java.

## Why we need it now

We will swap the HashMap for MongoDB in a later milestone **without changing domain or application code**. That swap is the proof that the hexagon works. If we put `MongoTemplate` (or even a `HashMap`) inside `Product`, that swap would rewrite business rules.

## Alternatives and trade-off

- **Classic layered (controller / service / repository):** fewer files, faster to start. Persistence and HTTP details leak into business logic. We would rewrite more when MongoDB arrives.
- **Inbound port interface** in front of `ProductService`: textbook hexagonal, extra type we do not need. The controller calling `ProductService` directly is a common, smaller hexagon.

Trade-off accepted: more packages than a tutorial CRUD app, in exchange for a domain that stays testable and independent of Spring.

## Money (domain value object)

Prices are never `double`. `0.1 + 0.2 != 0.3` in floating point, so ledgers stop balancing.

| Layer | Shape |
| --- | --- |
| Domain | `Money(BigDecimal amount, Currency currency)`. Scale is the ISO 4217 minor-unit count (`IDR` = 2, `JPY` = 0). Adding or comparing different currencies throws. |
| JSON | `{"amount": "25000.00", "currency": "IDR"}` — amount is a **string** because JavaScript numbers are doubles. |
| Storage (later) | integer minor units + currency code, so Postgres, MongoDB, Redis, and Avro all store the same thing. |

`RoundingMode.HALF_EVEN` and `allocate()` are **not** in this milestone. They appear when we divide money (discounts, commission). Construction uses `UNNECESSARY`: extra fraction digits are rejected, not silently rounded.

A SKU price must be **positive**. `Money` itself may be zero (useful later for adjustments); the SKU rule lives on `Sku`.

## Where it lives

```
services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/
  domain/           Product, Sku, Money          (no Spring imports)
  application/      ProductService, ProductNotFoundException
    port/           ProductRepository            (outbound port)
  adapter/
    in/web/         ProductController, JSON DTOs, exception handler
    out/memory/     InMemoryProductRepository
```

## Verify

From `services/catalog-service` (Java 25):

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

In another terminal:

```powershell
# create
curl.exe -s -D - -H "Content-Type: application/json" -d "{\"name\":\"Ceramic mug\",\"skus\":[{\"code\":\"MUG-RED\",\"price\":{\"amount\":\"25000.00\",\"currency\":\"IDR\"}}]}" http://localhost:8080/api/v1/products

# get (paste the id from the create response)
curl.exe -s http://localhost:8080/api/v1/products/<id>

# missing id -> 404
curl.exe -s -D - -o NUL http://localhost:8080/api/v1/products/00000000-0000-0000-0000-000000000000
```

`domain` must have zero `import org.springframework` lines. The context-load test starts the app without a database.

## Questions

1. Why does `ProductRepository` live under `application`, not under `adapter`?
2. When we replace the HashMap with MongoDB, which packages should change, and which should not?
3. Why is JSON `amount` a string instead of a number?
