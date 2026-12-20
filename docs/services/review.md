# Review service

Read first: [Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md).

Review-service stores product reviews in MongoDB. A customer may review only after a completed purchase. Purchase eligibility lives in Postgres database `reviews`. A restart keeps both the reviews and the purchase rows.

Port 8092. MongoDB database `reviews`. Postgres database `reviews`. Flyway owns the purchase table. Hikari pool size is 10.

## Internal flow

`order.order.confirmed.v1` records `(orderId, sku, buyerId)` in Postgres. If that order id is already stored, the write is ignored. `POST` review loads that purchase, checks the caller is the buyer, and rejects a second review for the same order. `GET` by SKU is public.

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

Eligibility is the Postgres purchase log. The review document is MongoDB.

## Related concepts

[Kafka basics](../concepts/kafka-basics.md), [Databases per service](../concepts/databases-per-service.md)

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/review-service/src/main/java/com/andaru/ecommerce/review/application/ReviewService.java
- services/review-service/src/main/java/com/andaru/ecommerce/review/adapter/out/persistence/JpaPurchaseLog.java
- services/review-service/src/main/resources/application.yml
- services/review-service/src/main/resources/db/migration/V1__purchases.sql
-->
