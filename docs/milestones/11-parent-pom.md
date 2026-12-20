!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Microservices](../concepts/microservices.md).

# M11 — Shared parent POM

## What it is

Both services used to copy the same Maven preamble: Spring Boot **4.2.0**, Java **25**, Surefire `*Test` + `*IT`, ArchUnit **1.4.1**. A third service would copy it again, and a Boot upgrade would mean N edits.

The repo root is now a Maven **aggregator + parent**:

- `packaging: pom` — no `src/`, no jar of its own
- `<modules>` lists `catalog-service` and `inventory-service`
- parent of *this* POM is still `spring-boot-starter-parent`
- each service POM’s parent is `com.andaru.ecommerce:java-ecommerce`, `relativePath` `../../pom.xml`

Shared knobs live once: `java.version`, `archunit.version` + `dependencyManagement`, Surefire includes. Each service POM keeps **only** its own dependencies (Mongo vs JPA/Flyway) and `spring-boot-maven-plugin` (that plugin must not run on the aggregator, or Maven would try to repackage a POM).

`./mvnw -B test` from the **repo root** runs both modules. Each service still has its own `mvnw`, so CI jobs do not change shape. The GitHub cache path now includes the root `pom.xml` as well as the service POM, because Maven reads the parent when you build from a subdirectory.

## Why we need it now

Two copies already drifted in small ways (Testcontainers modules, Flyway). Order-service is next. Without a parent, Boot 4.2.0 → 4.2.x is a hunt through every `pom.xml`.

## Alternatives and trade-off

- **Keep copying:** zero Maven concepts, N upgrades.
- **BOM-only (`dependencyManagement` without `<modules>`):** versions shared, `mvn test` from root does not exist. We want the reactor too.
- **Gradle `buildSrc` / version catalog:** different tool. The repo is Maven.
- **Publish the parent to Maven Central:** useful when services live in separate git repos. These services share this tree, so `relativePath` is enough.

Java code, hexagon, Flyway, and `@Version` do not change.

## Where it lives

- `pom.xml` (repo root)
- `mvnw` at the root (same wrapper as the services)
- `services/*/pom.xml` — parent + unique deps
- `.github/workflows/ci.yml` — cache both the root and the service POM

## Verify

From the repo root:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
.\mvnw.cmd -B test
```

Both `catalog-service` and `inventory-service` should run. From a service folder, the old command still works:

```powershell
cd services\inventory-service
.\mvnw.cmd -B test
```

Open `services/catalog-service/pom.xml`: there is no `spring-boot-starter-parent` and no `<java.version>`. Those come from `../../pom.xml`.

Change nothing about HTTP or databases in this milestone.

## Questions

1. Why does the aggregator use `packaging: pom` instead of `jar`?
2. Why is `spring-boot-maven-plugin` listed in each service, not in the parent `<plugins>`?
3. What happens to `relativePath` if inventory-service is later moved to its own git repository?
