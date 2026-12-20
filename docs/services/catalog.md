# Catalog service

Read first: [Hexagonal architecture](../concepts/hexagonal-architecture.md), [Caching](../concepts/caching.md), [CQRS search](../concepts/cqrs-search.md).

Catalog-service owns products and SKUs. Guests can read visible products. Sellers and admins can create or rename. Admins can hide.

Port 8083. MongoDB database `catalog`. Redis cache for detail reads, TTL 5 minutes.

## Internal flow

A write saves MongoDB, evicts cache keys, then publishes `catalog.catalog.product.changed.v1` if Kafka events are enabled. A detail read checks Redis, then MongoDB. A hidden product is returned as not found. A list reads MongoDB only, skips hidden products, and pages by name.

Seller id on create is the JWT `sub`. A seller may rename only their own product. An admin may rename any product.

## HTTP API

- `GET /api/1.0/products`, `GET /api/1.0/products/{id}`, `GET /api/1.0/products/sku/{code}`: public
- `POST /api/1.0/products`: seller or admin
- `PUT /api/1.0/products/{id}`: seller or admin
- `POST /api/1.0/products/{id}/hide`: admin

## Events

Publishes JSON `catalog.catalog.product.changed.v1`. Consumes nothing. This publish is a dual write, not an outbox.

## Outbound calls

MongoDB, Redis, Kafka. No HTTP calls to other shop services.

## Important code

```java
public Product create(String name, List<Sku> skus, String sellerId) {
	var created = products.save(new Product(UUID.randomUUID(), name, skus, sellerId));
	cache.evict(created);
	events.changed(created);
	return created;
}
```

The application talks to ports. Mongo, Redis, and Kafka are adapters.

## Related concepts

[Hexagonal architecture](../concepts/hexagonal-architecture.md), [Caching](../concepts/caching.md), [CQRS search](../concepts/cqrs-search.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/application/ProductService.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductController.java
- services/catalog-service/src/main/resources/application.yml
-->
