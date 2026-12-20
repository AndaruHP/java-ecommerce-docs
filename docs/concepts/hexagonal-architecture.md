# Hexagonal architecture

Read first: [Microservices](microservices.md).

## The problem

A product has rules: a name must not be blank, a product needs at least one SKU, SKU codes must be unique, a price is money. If those rules live inside the HTTP controller, a new API path copies them. If they live inside MongoDB code, a store change rewrites them.

The shop needs the business rules to stay still while HTTP, databases, and brokers change at the edges.

## The idea

**Hexagonal architecture**, also called ports and adapters, puts business rules in the center. The center does not import Spring, HTTP, JSON, or a database driver.

A **port** is an interface the center owns. An **adapter** is the plug at the edge.

- An **inbound adapter** calls the application. Here that is usually an HTTP controller.
- An **outbound adapter** is something the application calls. Here that is MongoDB, Redis, Kafka, Postgres, or another HTTP service.

## Role in this project

Each shop service copies this layout. Catalog is the clearest example. The gateway is the exception: it is a reverse proxy, not a hexagon, and it has no product rules.

There is no inbound port interface. The controller calls the application class directly. That is a smaller hexagon than the textbook version.

## How it works here

1. An HTTP controller receives `/api/1.0/...`.
2. The controller calls an application service, such as `ProductService`.
3. The application service uses domain objects, such as `Product` and `Sku`.
4. When it needs storage or a broker, it calls a port: `ProductRepository`, `ProductCache`, `ProductEvents`.
5. An outbound adapter fulfills that port.

ArchUnit tests check three rules: domain must not depend on Spring, domain must not depend on adapters, and application must not depend on adapters. Application **may** use Spring annotations such as `@Service`.

```mermaid
flowchart LR
  Http[HTTP adapter] --> App[Application]
  App --> Domain[Domain]
  App --> Port[Port]
  Port --> Mongo[Mongo adapter]
  Port --> Redis[Redis adapter]
  Port --> Kafka[Kafka adapter]
```

## Important code

The repository port belongs to the application. It does not mention MongoDB:

```java
public interface ProductRepository {
	Product save(Product product);
	Optional<Product> findById(UUID id);
	Optional<Product> findBySku(String sku);
	PagedProducts findPage(int page, int size);
}
```

A read uses the cache port first, then the repository port. Hidden products are treated as missing after the load:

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

The domain `Product` constructor enforces the rules in plain Java. It has no Spring imports. That is what the ArchUnit test is protecting.

## Trade-offs

The extra packages look like ceremony on a small CRUD service. The payoff is that catalog can change cache or broker adapters without rewriting `Product`.

The ceiling: ArchUnit sees one module's bytecode. It does not prove the whole shop is hexagonal. The gateway stays outside the pattern on purpose.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/application/ProductService.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/application/port/ProductRepository.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/domain/Product.java
- services/catalog-service/src/test/java/com/andaru/ecommerce/catalog/HexagonalArchitectureTest.java
-->
