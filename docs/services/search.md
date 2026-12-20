# Search service

Read first: [CQRS search](../concepts/cqrs-search.md), [Kafka basics](../concepts/kafka-basics.md).

Search-service keeps the OpenSearch read model and answers guest searches.

Port 8094. OpenSearch index `products` at port 9200. Local OpenSearch security is disabled.

## Internal flow

A catalog change event upserts one document. The document keeps `hidden`. The query always filters `hidden=false`, can filter `sellerId`, and runs `multi_match` on name and SKUs. Results sort by `name.keyword`.

If search-service is down while a product is created, that product stays missing from search until the event is consumed.

## HTTP API

- `GET /api/1.0/search?q=&sellerId=`: public

The search API is not paginated.

## Events

Consumes `catalog.catalog.product.changed.v1`, group `search-service`. No dead-letter topic.

## Outbound calls

OpenSearch HTTP, no credentials.

## Important code

```java
filters.add(Map.of("term", Map.of("hidden", false)));
if (sellerId != null && !sellerId.isBlank()) {
	filters.add(Map.of("term", Map.of("sellerId", sellerId)));
}
```

Hide does not delete the document. Query-time filter is what removes it from guest results.

## Related concepts

[CQRS search](../concepts/cqrs-search.md), [Kafka basics](../concepts/kafka-basics.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/web/SearchController.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/out/opensearch/OpenSearchProductIndex.java
-->
