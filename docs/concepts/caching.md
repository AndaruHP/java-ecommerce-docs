# Caching with Redis

Read first: [Databases per service](databases-per-service.md), [Hexagonal architecture](hexagonal-architecture.md).

## The problem

A product page reads the same product many times. If every read hits MongoDB, the database does repeated work for data that rarely changes. A cache can answer the hot read. A cache can also serve a stale product after a rename or a hide, if writes do not invalidate it.

## The idea

A **cache** is a short-lived copy of data, kept closer or cheaper than the source of truth. **Cache-aside** means the application checks the cache first. On a miss, it loads the database and then fills the cache. On a write, it deletes the cached keys instead of trying to update every copy.

## Role in this project

Catalog-service caches product **detail** reads in Redis. MongoDB stays the source of truth. Catalog **list** pages are not cached.

Keys are `catalog:product:{id}` and `catalog:sku:{code}`. TTL is 5 minutes. The cached value is JSON, with money as a string.

Cart data also lives in Redis, but a cart is the source of truth for that service, not a cache of another store.

## How it works here

1. `GET` by id or SKU asks the cache.
2. On a hit, catalog rebuilds the product from JSON.
3. On a miss, catalog loads MongoDB and writes both cache keys with the TTL.
4. After the load, a hidden product is treated as not found.
5. Create, rename, and hide save MongoDB, then evict the old and new keys, then publish the product-changed event.

```mermaid
flowchart TD
  Get[GET product] --> Hit{Cache hit?}
  Hit -->|yes| Return[Return product]
  Hit -->|no| Mongo[Load MongoDB]
  Mongo --> Fill[Fill cache]
  Fill --> Return
  Write[Rename or hide] --> Evict[Evict keys]
```

## Important code

```java
public Product get(UUID id) {
	var found = cache.findById(id).orElseGet(() -> {
		var loaded = products.findById(id).orElseThrow(() -> new ProductNotFoundException(id));
		cache.put(loaded);
		return loaded;
	});
	if (found.hidden()) {
		throw new ProductNotFoundException(id);
	}
	return found;
}
```

Eviction deletes the id key and every SKU key for that product. The next read refills from MongoDB.

## Trade-offs

Cache-aside speeds repeated detail reads. The ceiling: GET and SET are not atomic with MongoDB, so a concurrent read can refill stale JSON after a rename. There is no stampede lock. If Redis is required and down, the GET fails. List reads still hit MongoDB every time. TTL is the stale-read bound if an eviction is missed.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/application/ProductService.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/redis/RedisProductCache.java
- services/catalog-service/src/main/resources/application.yml
-->
