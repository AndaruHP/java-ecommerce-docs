# One story, end to end

Read first: [What we are building](../start-here/what-we-are-building.md), [The map](the-map.md).

This page tells one purchase at a high level. It does not replace the slow checkout journey. It shows the whole shop as one story, then points you at the page that walks every call.

Alice buys one mug from Bob.

## Try this first

If the shop is running:

1. Log in as `bob` / `bob`. If the catalog is empty, open Seller and create a product. Use SKU `DEMO-SKU-1`, price `75000.00` IDR, and stock 20.
2. Log out. Open Catalog as a guest. You should see the mug. You should not be able to add it to a cart until you log in.
3. Log in as `alice` / `alice`. Open the mug, add it to the cart, and check out.
4. You should land on an order page with status `PAID`.
5. Open Mailpit at [http://localhost:8025](http://localhost:8025). A confirmation email should appear a moment later.
6. Go back to the product page. After a successful paid order, Alice can write a review.

If any of those screens fail, stop and read the matching step below. The slow version of the pay click is [What happens when Alice clicks Checkout](../journeys/alice-clicks-checkout.md).

## Before Alice arrives

Bob lists the mug in catalog-service. Catalog stores the product in MongoDB. Catalog also publishes a product-changed message. Search-service hears that message and updates OpenSearch, so a later search for "mug" can find it.

Bob sets stock in inventory-service. Stock lives in Postgres, separate from the product document. A product can exist with zero stock. The product page asks inventory for the remaining count.

A guest can see both of those reads. A guest cannot buy.

## Alice shops

Alice logs in at Keycloak and comes back with a token. She adds `DEMO-SKU-1` to her cart. Cart-service stores that cart in Redis, under Alice's user id. The cart in this project allows one seller at a time.

When she clicks Place order, the browser sends one request to the gateway. Order-service then does the checkout work: read the cart, reserve stock, save the order, charge the mock payment, and book the mock shipment.

If payment succeeds, the order becomes `PAID` and the browser opens the order page. That HTTP response does not wait for the email.

## After the order is paid

Order-service writes a confirmed event. Debezium copies it to Kafka. Then three services react:

- notification-service sends the Mailpit email
- review-service remembers that Alice bought this SKU on this order
- recommendation-service records the purchase for later "bought together" lists

Alice can refresh the order page and see the saga status. She can write one review for that order.

## The story in one diagram

The sections above are the full story. This picture only shows the main hand-offs.

```mermaid
flowchart TD
  Bob[Bob] --> Gateway[Gateway]
  Gateway --> Catalog[Catalog]
  Alice[Alice] --> Gateway
  Gateway --> Order[Order]
  Order --> Paid[PAID]
  Order --> Kafka[Kafka]
  Kafka --> Mailpit[Mailpit]
```

**Catalog** here stands for the product listing path, including inventory for stock. **Order** stands for checkout, including cart, payment, and shipping. The checkout journey names those extra services.

## Where Carol fits

Carol is not on the happy-path purchase. She uses admin-service. She can approve a seller application, hide a listing, and read payouts after successful payments.

Bob is already a seller in the local login data. A brand-new applicant can be marked approved in identity-service. The current identity-service does not add the seller role in Keycloak. That is a ceiling of this shop today.

## What to remember

- Bob lists the product and sets stock before Alice can buy.
- Guests can browse and search. Alice must log in to use a cart and check out.
- Checkout is one browser request. Order-service then talks to the other checkout services.
- `PAID` can appear before the email. The email is later work.
- The slow, click-by-click version of payment is the checkout journey.

## Where this was checked

- `frontend/js/app.js` (`catalogPage`, `searchPage`, `checkoutPage`, `orderPage`, `sellerPage`, `adminPage`)
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductController.java`
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java`
- `services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java`
- `services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/web/StockController.java`
- `services/cart-service/src/main/java/com/andaru/ecommerce/cart/adapter/in/web/CartController.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java`
- `services/notification-service/src/main/java/com/andaru/ecommerce/notification/adapter/in/kafka/OrderConfirmedListener.java`
- `services/review-service/src/main/java/com/andaru/ecommerce/review/adapter/in/kafka/OrderConfirmedListener.java`
- `services/recommendation-service/src/main/java/com/andaru/ecommerce/recommendation/adapter/in/kafka/OrderConfirmedListener.java`
- `services/identity-service/src/main/java/com/andaru/ecommerce/identity/application/IdentityService.java`
- `services/admin-service/src/main/java/com/andaru/ecommerce/admin/adapter/in/web/AdminController.java`
- `deploy/keycloak/marketplace-realm.json`

Verified against java-ecommerce commit `84185d1`.
