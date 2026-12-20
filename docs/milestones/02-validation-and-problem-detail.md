!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [HTTP API design](../concepts/http-api-design.md).

# M2 — Bean Validation and ProblemDetail

## What it is

Two related ideas, both at the HTTP edge (`adapter/in/web`):

1. **Jakarta Bean Validation** — declare rules on the request DTO (`@NotBlank`, `@NotEmpty`, `@Valid`). Spring runs them **before** the controller method body. Invalid input never reaches `ProductService`.
2. **RFC 9457 Problem Details** — a standard JSON shape for errors, with `Content-Type: application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Validation failed",
  "errors": [{ "field": "name", "message": "must not be blank" }]
}
```

`errors` is an extension we add so the client can highlight fields. The spec allows extra members.

## Why we need it now

M1 returned a bare `400` with a plain string, or a `404` with an empty body. That is unusable for a frontend: no field names, no stable machine-readable status, and every service would invent its own error JSON.

Bean Validation and ProblemDetail are the HTTP contract. Domain constructors stay as a second line of defense (a SKU with price `0` still fails in `Sku`, even if someone calls `ProductService` from a test without going through HTTP).

## Alternatives and trade-off

- **Validate only in the domain:** one place for rules, but HTTP then always looks like `400` + a sentence. No field-level errors, and the client cannot show “name is required” next to the name box.
- **Validate only on the DTO:** nicer HTTP, but a future Kafka adapter could bypass those annotations. Keep both: DTO for the HTTP shape, domain for invariants that must always hold.
- **Spring Boot default `/error` JSON** (`timestamp`, `status`, `error`, `path`): not a standard, and it hides field errors. RFC 9457 is what API clients and gateways expect.
- **RFC 7807:** the previous number for the same spec. RFC 9457 replaced it; the JSON is the same idea.

`spring.mvc.problemdetails.enabled=true` turns Spring MVC’s own exceptions (malformed JSON, bad path UUID) into ProblemDetail as well. Our `@RestControllerAdvice` is ordered first so we can attach the `errors` array for `@Valid` failures, and map `ProductNotFoundException` to 404.

## Where it lives

- Annotations: `adapter/in/web/ProductApi.java` (request records only — responses are not validated)
- `@Valid` on `ProductController.create`
- `adapter/in/web/CatalogExceptionHandler.java` maps exceptions to `ProblemDetail`
- `spring.mvc.problemdetails.enabled: true` in `application.yml`

Domain is unchanged.

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

In another terminal:

```powershell
# 400 + field errors (blank name)
curl.exe -s -D - -H "Content-Type: application/json" -d "{\"name\":\"\",\"skus\":[{\"code\":\"MUG-RED\",\"price\":{\"amount\":\"25000.00\",\"currency\":\"IDR\"}}]}" http://localhost:8080/api/v1/products

# 404 problem
curl.exe -s -D - http://localhost:8080/api/v1/products/00000000-0000-0000-0000-000000000000
```

Look for `Content-Type: application/problem+json` and a `status` field in the body.

## Questions

1. Why are `@NotBlank` / `@NotEmpty` on the DTO, not on `Product`?
2. If Bean Validation already rejects a blank name, why does `Product` still reject a blank name in its constructor?
3. Why is `404` a ProblemDetail instead of an empty body?
