# One story, end to end

Read first: [What we are building](../start-here/what-we-are-building.md), [The map](the-map.md).

This page tells one purchase as the main technical path. It does not replace the slower checkout journey. It shows how listing, login, cart, saga, and later Kafka work fit together.

A seller lists a mug. A customer buys one unit of `DEMO-SKU-1`.

## Before the customer arrives

The seller lists the mug in catalog-service. Catalog stores the product in MongoDB, evicts cache keys, and publishes `catalog.catalog.product.changed.v1`. Search-service hears that message and updates OpenSearch, so a later search for "mug" can find it.

The seller sets stock in inventory-service. Stock lives in Postgres, separate from the product document. A product can exist with zero stock. The product page asks inventory for the remaining count.

A guest can see both of those reads. A guest cannot buy.

## The customer shops

The customer logs in at Keycloak with PKCE and comes back with a token. Adding `DEMO-SKU-1` to the cart stores that cart in Redis, under the JWT `sub`. The cart allows one seller at a time. Checkout still accepts only one SKU.

When the customer clicks Place order, the browser sends one request to the gateway: `POST /api/1.0/orders` with an `Idempotency-Key`. Order-service then runs the saga: read the cart with the buyer token, reserve stock with the machine token, save the pending order and outbox row, charge the mock payment, and book the mock shipment.

If payment succeeds, the order becomes `PAID` and the browser opens the order page. That HTTP response does not wait for the email.

## After the order is paid

Order-service writes `order.order.confirmed.v1` to the outbox in the same Postgres transaction as the paid update. Debezium copies that row to Kafka. Then three services react:

- notification-service sends the Mailpit email to `buyer@marketplace.local`
- review-service remembers that this buyer bought this SKU on this order
- recommendation-service records the purchase for later trending and bought-together lists

The customer can refresh the order page and see the saga status. One review is allowed for that order.

## The story in one diagram

```mermaid
flowchart TD
  Seller[Seller lists mug] --> Gateway[Gateway]
  Gateway --> Catalog[Catalog]
  Customer[Customer checks out] --> Gateway
  Gateway --> Order[Order saga]
  Order --> Paid[PAID]
  Order --> Kafka[Kafka]
  Kafka --> Mailpit[Mailpit]
```

**Catalog** here stands for the product listing path, including inventory for stock. **Order** stands for checkout, including cart, payment, and shipping.

## Where the admin fits

The admin is not on the happy-path purchase. Admin-service can approve a seller application, hide a listing, and read payouts after successful payments.

A local seller account already has the seller role in Keycloak. A brand-new applicant can be marked `APPROVED` in identity-service. Identity-service does not add the seller role in Keycloak. That is a ceiling of this shop today.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- frontend/js/app.js
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/application/ProductService.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/notification-service/src/main/java/com/andaru/ecommerce/notification/application/NotificationService.java
- services/identity-service/src/main/java/com/andaru/ecommerce/identity/application/IdentityService.java
- services/admin-service/src/main/java/com/andaru/ecommerce/admin/application/AdminService.java
-->
