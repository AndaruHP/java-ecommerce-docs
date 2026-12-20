# Recommendation service

Read first: [Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md).

Recommendation-service keeps rule-based trending, bought-together, and similar lists. Local storage is Redis.

Port 8095.

## Internal flow

A confirmed order increments the SKU's trending count and remembers the SKU. If the same buyer had a previous SKU in this process, the two SKUs are paired for bought-together. Similar SKUs are other known SKUs with the same family prefix, score 1, limit 10.

The last-SKU-per-buyer map is always in process memory, even when Redis holds the lists. A restart breaks the bought-together chain.

## HTTP API

All public:

- `GET /api/1.0/recommendations/trending`
- `GET /api/1.0/recommendations/bought-together?sku=`
- `GET /api/1.0/recommendations/similar?sku=`

## Events

Consumes `order.order.confirmed.v1`, group `recommendation-service`.

## Outbound calls

Redis.

## Important code

```java
store.incrementTrending(sku);
store.rememberSku(sku);
if (buyerId != null && !buyerId.isBlank()) {
	var previous = lastSkuByBuyer.put(buyerId, sku);
	if (previous != null && !previous.equals(sku)) {
		store.pair(previous, sku);
	}
}
```

Similar is a prefix rule, not an embedding model.

## Related concepts

[Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/recommendation-service/src/main/java/com/andaru/ecommerce/recommendation/application/RecommendationService.java
- services/recommendation-service/src/main/resources/application.yml
-->
