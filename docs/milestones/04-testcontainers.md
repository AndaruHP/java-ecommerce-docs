!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [CI pipeline](../operations/ci-pipeline.md).

# M4 — Testcontainers

## What it is

Testcontainers starts a **real** MongoDB in Docker for the duration of a JUnit test, then throws it away. The test talks to the same driver and document mapping as production, not to a fake.

`@ServiceConnection` is Spring Boot’s glue: it reads the container’s host/port and wires `MongoConnectionDetails`. That **overrides** `spring.mongodb.uri` in `application.yml`, so the IT does not accidentally hit your Compose instance on `localhost:27017`.

The test goes through `ProductService` (the application), not `MongoTemplate`. If the adapter mapping is wrong, this test fails. `ProductDocumentTest` only checks mapping in memory; this IT checks mapping **plus** the driver, UUID encoding, and the real server.

## Why we need it now

M3 proved persistence by hand (start Compose, curl, restart). That is easy to skip and easy to get wrong (hitting the wrong database). An IT makes `.\mvnw.cmd test` fail if Mongo round-trip breaks, including on CI later.

H2 / embedded Mongo / mocking `MongoTemplate` would not catch:

- UUID representation (`STANDARD` vs `JAVA_LEGACY`)
- `amountMinor` stored as BSON int64
- Spring Data writing `_class` and reading the record back

## Alternatives and trade-off

- **Manual Compose + curl:** what we did in M3. Good for learning, not a regression net.
- **Flapdoodle embedded Mongo:** no Docker, but it is not the MongoDB you run in production, and it lags real versions.
- **Mock the repository:** tests the controller, not persistence. We already have `@WebMvcTest` for that.
- **Testcontainers Cloud / shared container reuse:** faster later; not needed yet.

Cost: Docker must be running, and the first run pulls `mongo:8` (already pulled if you ran Compose). Tests are slower than unit tests. That is the point.

## Where it lives

- `src/test/java/.../adapter/out/persistence/ProductPersistenceIT.java`
- test deps: `spring-boot-testcontainers`, `testcontainers-mongodb`, `testcontainers-junit-jupiter`
- Surefire includes `*IT.java` so `mvn test` runs it

Production code did not change.

## Verify

Docker Desktop must be running.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
```

You should see a container start in Docker Desktop, then disappear after the test class. Compose Mongo on 27017 can stay up; the IT uses a **different** container and port.

## Questions

1. Why does `@ServiceConnection` beat `spring.mongodb.uri=localhost:27017` in `application.yml`?
2. Why call `ProductService` in the IT instead of `MongoTemplate`?
3. What bug would this catch that `ProductDocumentTest` would miss?
