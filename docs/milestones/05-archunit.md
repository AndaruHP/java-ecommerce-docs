!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Hexagonal architecture](../concepts/hexagonal-architecture.md).

# M5 — ArchUnit

## What it is

ArchUnit is a unit-test library that reads compiled `.class` files and asserts on **dependencies**. It does not start Spring, Mongo, or HTTP. If someone puts `import org.springframework...` in `domain/Product.java`, this test fails on `mvn test`.

The rules we freeze:

1. `domain` must not depend on `org.springframework..`
2. `domain` must not depend on `adapter`
3. `application` must not depend on `adapter` (it may depend on the port interface, which lives in `application`)

That is the hexagon as a regression test. Code review can miss a stray import; this cannot.

`ImportOption.DoNotIncludeTests` keeps test classes out of the analysis. Tests are allowed to know about adapters.

## Why we need it now

M1–M4 relied on discipline: “do not import Spring in domain.” Discipline erodes. The Mongo adapter was the first real temptation (`@Document` on `Product`). ArchUnit makes that a red bar instead of a comment in a learning note.

## Alternatives and trade-off

- **Checkstyle / forbidden-apis:** can ban `org.springframework` in a package, but the rules are clumsier than ArchUnit’s fluent API.
- **Module-info / Gradle `domain` project:** stronger isolation (compiler-enforced), more repo structure than we need for one service.
- **Trust review:** free, and it fails as soon as two people are tired.

ArchUnit only sees bytecode of this module. It will not catch a future shared jar that already depends on Spring if domain uses that jar’s types. For one service, package rules are enough.

## Where it lives

- `src/test/java/.../HexagonalArchitectureTest.java`
- test dependency `archunit-junit5` 1.4.1

Production code did not change.

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd "-Dtest=HexagonalArchitectureTest" test
```

To see a failure on purpose: add `import org.springframework.stereotype.Component;` to `domain/Product.java` and run the same command. Then revert.

## Questions

1. Why is “no Spring in domain” a test, not only a code-review comment?
2. Why may `application` import Spring (`@Service`) but must not import `adapter`?
3. What would happen if `@Document` were put on `domain.Product` instead of `ProductDocument`?
