# Synchronous vs asynchronous

Read first: [The map](the-map.md), [One story, end to end](one-story.md), [Kafka topic](../start-here/glossary.md#kafka-topic).

This page is about waiting. Some work in this shop happens while Alice's browser is still waiting for a response. Other work happens after that response, when another program reads a message.

## Try this first

If the shop is running:

1. Log in as `alice` / `alice` and place an order for one in-stock SKU.
2. Watch the order page. You should see `PAID` as soon as checkout returns.
3. Immediately open Mailpit at [http://localhost:8025](http://localhost:8025). The confirmation email may not be there yet.
4. Wait a moment and refresh Mailpit. The email should appear.

That gap is the lesson. Checkout waited for payment and shipping. It did not wait for email.

A second try, if Bob can list a product:

1. Log in as Bob and create a new product.
2. Search for its name at once.
3. If search misses, wait a moment and search again. Search is updated from a Kafka message, not from the same HTTP call that saved the product.

## The problem

Alice clicks Place order. She needs to know whether the mug is hers.

If checkout waited for every later job, a slow mail server would make the Place order button hang. If checkout waited for nothing at all, the page could say success before stock was reserved or payment finished.

The shop uses both styles, on purpose.

## Two ways for programs to talk

A **synchronous** call is a request that waits for a response. In this shop that call is HTTP. Order-service asks inventory-service to reserve stock, then waits for "reserved" or "not enough stock". Alice's browser waits for the gateway, and the gateway waits for order-service.

An **asynchronous** message is a fact that is published for whoever is listening. The sender does not wait for those listeners to finish. In this shop that log is **Kafka**. A **topic** is a named stream inside Kafka.

HTTP is used when the caller needs the answer now. Kafka is used when other services should react, and the original caller can continue.

## What checkout waits for

When Alice checks out, these steps are HTTP, and they wait:

1. The browser calls the gateway.
2. The gateway calls order-service.
3. Order-service calls cart-service and waits for Alice's cart.
4. Order-service calls inventory-service and waits for the reserve.
5. If Alice typed a voucher, order-service calls promotion-service and waits.
6. Order-service calls payment-service and waits for `SUCCEEDED`, `FAILED`, or `PENDING`.
7. On payment success, order-service calls shipping-service and waits for the shipment.

If inventory is down, checkout fails. That is the point of waiting: Alice should not see `PAID` if stock was not reserved.

Payment `DELAY` is the odd case. Payment-service answers `PENDING` at once. The first HTTP response can still be a pending order. About 2 seconds later, payment-service calls order-service back. That callback is a **webhook**: an HTTP call that one service makes when something finishes.

## What checkout does not wait for

After payment and shipping succeed, order-service writes `order.order.confirmed.v1` to the outbox table, in the same Postgres transaction as the order update. Then it can answer Alice.

Debezium later copies that row to Kafka. Notification, review, and recommendation listen. If Mailpit is slow, Alice still has a paid order. If Kafka is down, the order stays paid, and the email waits until the event can be published.

The same idea appears when Bob lists a product. Catalog-service saves MongoDB, then publishes `catalog.catalog.product.changed.v1`. Search-service updates OpenSearch when it hears that message. Catalog does not wait for search to finish.

## The two paths in one picture

The words above are the lesson. This picture only separates "wait" from "later".

```mermaid
flowchart TD
  Click[Alice clicks Place order] --> Http[HTTP calls that wait]
  Http --> Paid[Browser sees PAID]
  Paid --> Later[Kafka message later]
  Later --> Email[Email, review right, recommendations]
```

## Why both exist

If everything were HTTP, every listener would sit on Alice's request. One slow listener would slow checkout. One down listener could fail a purchase that already took money.

If everything were Kafka, Alice could not know, in the same click, whether stock was reserved. Checkout needs answers.

The ceiling: catalog's product-changed publish is not the same outbox path as orders. If Kafka is down after the Mongo save, search can lag until a later change. Order events are written to the outbox first, so a paid order is not forgotten just because Kafka was briefly down.

## What to remember

- Synchronous means the caller waits for the answer. This shop uses HTTP for that.
- Asynchronous means the sender publishes a fact and does not wait for listeners. This shop uses Kafka for that.
- Checkout waits for cart, stock, payment, and shipping.
- Checkout does not wait for email, review rights, or recommendations.
- If the order page says `PAID` and Mailpit is still empty, wait and refresh. That is later work, not a failed payment.

## Where this was checked

- `frontend/js/app.js` (`checkoutPage`, `orderPage`, `searchPage`)
- `services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestCartClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestInventoryClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestPaymentClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestShippingClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestPromotionClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/PaymentWebhookController.java`
- `services/order-service/src/main/resources/application.yml`
- `services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java`
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java`
- `services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java`
- `services/notification-service/src/main/java/com/andaru/ecommerce/notification/adapter/in/kafka/OrderConfirmedListener.java`
- `deploy/debezium/orders-outbox.json`

Verified against java-ecommerce commit `84185d1`.
