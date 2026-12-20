# Review service

Read first: [Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md).

Review-service stores product reviews in MongoDB. A customer may review only after a completed purchase. Purchase eligibility is kept in memory.

Port 8092. MongoDB database `reviews`.

## Internal flow

`order.order.confirmed.v1` records `(orderId, sku, buyerId)` in memory. `POST` review loads that purchase, checks the caller is the buyer, and rejects a second review for the same order. `GET` by SKU is public.

A restart forgets purchases. Reviews themselves survive in MongoDB. Old orders cannot be reviewed again until the confirmed events are consumed again.

## HTTP API

- `GET /api/1.0/reviews?sku=`: public
- `POST /api/1.0/reviews`: customer

Failed writes return `409`.

## Events

Consumes `order.order.confirmed.v1`, group `review-service`.

## Outbound calls

None.

## Important code

```java
var purchase = purchases
		.findByOrderId(orderId)
		.orElseThrow(() -> new ReviewNotAllowedException("order is not a completed purchase"));
if (!purchase.matches(buyerId)) {
	throw new ReviewNotAllowedException("only the buyer may review this order");
}
```

Eligibility is the in-memory purchase log. The review document is MongoDB.

## Related concepts

[Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/review-service/src/main/java/com/andaru/ecommerce/review/application/ReviewService.java
- services/review-service/src/main/java/com/andaru/ecommerce/review/adapter/in/web/ReviewController.java
-->
