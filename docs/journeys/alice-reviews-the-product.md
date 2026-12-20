# Alice reviews the product

Read first: [What happens when Alice clicks Checkout](alice-clicks-checkout.md).

## Try this first

If the shop is running:

1. Place a successful order as Alice.
2. Open the order page. If the order is `PAID`, you should see a review form.
3. Submit a rating from 1 to 5 and a comment.
4. Open the product page. The review should appear.
5. Try to review the same order again. The shop should refuse the second review.

If the form says the order is not a completed purchase, wait a moment. Review-service learns about the purchase from Kafka, which can lag.

## The starting situation

Alice has a paid order. Review-service is running and has consumed `order.order.confirmed.v1`. Guests can read reviews. Only the buyer can write one.

## The steps

1. Checkout succeeds and writes the confirmed event.
2. Review-service writes a purchase row to Postgres for that order, SKU, and buyer. A restart keeps that row.
3. Alice opens the order page and submits `POST /api/1.0/reviews`.
4. Review-service checks that the caller is a customer, that the buyer matches, and that this order has no review yet.
5. The product page reads `GET /api/1.0/reviews?sku=...`.

## Diagram

```mermaid
sequenceDiagram
  participant Order
  participant Kafka
  participant Review
  participant Alice
  Order->>Kafka: order confirmed
  Kafka->>Review: remember purchase
  Alice->>Review: POST review
  Review-->>Alice: 201
```

## What can go wrong

| Step | What goes wrong | What the system does |
| --- | --- | --- |
| Write | Kafka has not recorded the purchase yet | `409` |
| Write | Caller is not the buyer | `409` |
| Write | Order already reviewed | `409` |
| Read | Guest | Allowed |

<!--
Checked files:
- frontend/js/app.js orderPage
- services/review-service OrderConfirmedListener
- services/review-service review controller and security
- services/review-service JpaPurchaseLog
-->

Verified against ecommerce project commit `02b2009`.
