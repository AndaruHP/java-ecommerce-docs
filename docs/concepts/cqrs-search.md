# CQRS read model for search

Read first: [Kafka basics](kafka-basics.md), [Caching with Redis](caching.md).

## The problem

Catalog stores products as MongoDB documents, which is a good write model. Search wants different questions: match a word in the name or SKU, hide hidden products, filter by seller. Running those queries on the write store couples search load to catalog writes and forces one model to serve two jobs.

## The idea

**CQRS** (Command Query Responsibility Segregation) splits writes and reads. The **write model** accepts changes. A **read model** is a separate store shaped for queries.

The read model is usually **eventually consistent**. It catches up after the write, often through an event.

## Role in this project

MongoDB is catalog's write model. OpenSearch is search-service's read model. Catalog publishes `catalog.catalog.product.changed.v1`. Search-service upserts an OpenSearch document. Guests query search-service, not MongoDB.

Hidden products stay in the index with `hidden: true` and are filtered out at query time.

## How it works here

1. Catalog creates, renames, or hides a product in MongoDB.
2. Catalog publishes a JSON event with id, name, seller id, hidden flag, and SKUs.
3. Search-service consumes the event and `PUT`s the document to index `products`.
4. `GET /api/1.0/search?q=&sellerId=` runs `multi_match` on name and SKUs, filters `hidden=false`, and can filter by seller.

```mermaid
flowchart LR
  Write[Catalog write] --> Mongo[(MongoDB)]
  Write --> Event[product.changed]
  Event --> Search[Search-service]
  Search --> Os[(OpenSearch)]
  Query[GET search] --> Os
```

## Important code

Catalog's publish is a direct Kafka send after the MongoDB save:

```java
public void changed(Product product) {
	kafka.send(TOPIC, product.id().toString(), json.writeValueAsBytes(ProductChangedMessage.from(product)));
}
```

Search writes with `refresh=true` so a local demo can find the document immediately after the consumer runs:

```java
var response = send(HttpRequest.newBuilder(base.resolve(INDEX + "/_doc/" + product.id() + "?refresh=true"))
		.header("Content-Type", "application/json")
		.PUT(HttpRequest.BodyPublishers.ofString(body))
		.build());
```

The query always adds `hidden: false`. A hidden listing can remain in OpenSearch and still disappear from guest search.

## Trade-offs

A separate read model lets search use OpenSearch without changing catalog's MongoDB documents. The ceiling: catalog dual-writes. A crash between save and publish leaves search stale. Search has no dead-letter topic. The search API is not paginated. OpenSearch security is disabled in local Compose.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/out/opensearch/OpenSearchProductIndex.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/web/SearchController.java
-->
