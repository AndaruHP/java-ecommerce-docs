!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Caching](../concepts/caching.md).

# M35 — catalog Redis cache

## What it is

Product **detail** is read far more than it is written. Mongo still owns the document. Redis holds a short-lived copy so GET does not hit Mongo on every storefront view.

Cache-aside:

```
GET /products/{id}  or  GET /products/sku/{code}
  Redis catalog:product:{id} / catalog:sku:{code}
    hit  → JSON → Product
    miss → Mongo → PUT Redis (TTL 5m) → Product

PUT /products/{id}  (rename)  or  POST create
  Mongo save → DELETE both keys  (do not write-through)
```

List pages stay on Mongo — a page is not one product, and invalidating “every list” is worse than no cache.

`PUT` is the write that makes invalidation real: a seller (or admin) changes the name, the next GET must not return the old string. Create still evicts so a reused SKU key cannot linger.

**Ceiling:** GET+SET is not atomic with Mongo (a read can refill stale JSON if it overlapped a rename). No stampede lock. Redis down = GET fails in prod (`catalog.cache.redis=true`). Tests force `redis: false` and an in-memory map.

## Why we need it now

Search (M36) will add another read path. Cache the source of truth first, while the key is still one product by id/SKU.

## Alternatives and trade-off

- **Spring `@Cacheable`:** fewer files, cache key and TTL hide in annotations, harder to show eviction of the SKU key.
- **Write-through on create:** extra Redis write that GET would do anyway; rename still must evict.
- **Cache the list:** needs a version key or short TTL; skip until a browse SLO exists.

## Where it lives

- `ProductCache` port — Redis adapter, in-memory fallback for tests
- Catalog `spring.data.redis` → compose `redis:7.4-alpine` 6379 (already used by cart)
- `PUT /api/1.0/products/{id}` `{name}` — owner or admin, evicts

## Verify

```powershell
docker compose up -d redis
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
```

`ProductServiceTest` must show one Mongo read on the first GET and zero extra reads on the second; rename must force a second read.

## Questions

1. Why evict on write instead of putting the new JSON immediately?
2. Why two Redis keys (id and sku) for one product?
3. Why is the product list not cached?
