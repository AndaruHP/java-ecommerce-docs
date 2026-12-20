!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [HTTP API design](../concepts/http-api-design.md).

# M6 — OpenAPI, pagination, and API versioning

## What it is

Three HTTP-edge features, still in `catalog-service`:

1. **Pagination.** `GET /api/1.0/products?page=0&size=20` returns a page, not the whole collection. `page` is 0-based. `size` is 1–100 (default 20). The body is `{ items, page, size, totalElements }`. The application type is `PagedProducts`; the Mongo adapter uses `skip`/`limit` (via `PageRequest`) plus a `count`.
2. **OpenAPI / Swagger UI.** springdoc reads the controller mappings and serves:
   - machine contract: `http://localhost:8080/v3/api-docs`
   - clickable UI: `http://localhost:8080/swagger-ui.html`
3. **API versioning (Spring Framework 7).** The version is a **path segment**, not a comment in `/v1/`. The mapping is `/api/{version}/products` with `version = "1.0"`, so the URL is `/api/1.0/products`. Spring rejects unknown versions with 400.

There is **no category filter** yet. Products have no category field; a query param that always returns everything would be a fake filter. Facets belong with search later.

## Why we need it now

A catalog that can only `GET` by id is not browsable. Returning every document in one JSON will break as soon as the collection grows. Pagination is the minimum list API.

OpenAPI is the contract other services and the future frontend will read. Writing a YAML file by hand duplicates the controller. springdoc generates it from the code.

Versioning in the path (`/api/1.0`) is the native Spring 7 mechanism. The old `/api/v1/...` string was a convention with no framework check. Now `version = "1.0"` is a first-class mapping; version `2.0` can be a second method later without renaming packages.

## Alternatives and trade-off

- **Offset pagination (`page`/`size`):** simple, what Spring Data and most HTTP APIs use. Deep pages (`page=9999`) get slower in Mongo. Cursor/seek pagination is better at huge scale; not needed yet.
- **Return `Page<ProductResponse>` from Spring Data:** fewer types, but `Page` leaks Spring Data JSON (`pageable`, `sort`) into the HTTP contract. `ProductPageResponse` is explicit.
- **springfox:** unmaintained. springdoc is the current library for Boot 4.
- **Header versioning (`X-API-Version`):** easier to add later without changing URLs; harder to try in a browser. Path version is visible and cache-friendly.
- **Category filter now:** needs a category on `Product`. YAGNI until catalog has categories.

## Where it lives

- `ProductController` — `GET` list, `@RequestMapping(..., version = "1.0")`
- `ProductService.list` / `ProductRepository.findPage` / `PagedProducts`
- `MongoProductRepository.findPage`
- `application.yml` — `spring.mvc.apiversion.use.path-segment: 1`
- `springdoc-openapi-starter-webmvc-ui` 3.2.1

## Verify

Docker + Mongo for the running app; tests need Docker for the IT.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
```

Then:

```powershell
docker compose up -d
.\mvnw.cmd spring-boot:run
```

```powershell
curl.exe -s "http://localhost:8080/api/1.0/products?page=0&size=20"
curl.exe -s http://localhost:8080/v3/api-docs
```

Open `http://localhost:8080/swagger-ui.html` and try **GET /api/1.0/products**.

Unknown version should fail:

```powershell
curl.exe -s -D - http://localhost:8080/api/9.0/products
```

## Questions

1. Why does the list API return `items` + `totalElements` instead of a bare JSON array?
2. Why is the version `1.0` a path segment that Spring parses, not just the letters `v1` in the URL?
3. What would you add for a second version `2.0` without breaking `1.0` clients?
