# Synchronous vs asynchronous

Read first: [The map](the-map.md), [One story, end to end](one-story.md), [Kafka basics](../concepts/kafka-basics.md).

This page is about waiting. Some work in this shop happens while the browser is still waiting for a response. Other work happens after that response, when another program reads a message.

## The problem

A customer clicks Place order and needs to know whether the mug is theirs.

If checkout waited for every later job, a slow mail server would make the Place order button hang. If checkout waited for nothing at all, the page could say success before stock was reserved or payment finished.

The shop uses both styles, on purpose.

## Two ways for programs to talk

A **synchronous** call is a request that waits for a response. In this shop that call is HTTP. Order-service asks inventory-service to reserve stock, then waits for "reserved" or "not enough stock". The browser waits for the gateway, and the gateway waits for order-service.

An **asynchronous** message is a fact that is published for whoever is listening. The sender does not wait for those listeners to finish. In this shop that log is **Kafka**. A **topic** is a named stream inside Kafka.

HTTP is used when the caller needs the answer now. Kafka is used when other services should react, and the original caller can continue.

## What checkout waits for

When a customer checks out, these steps are HTTP, and they wait:

1. The browser calls the gateway.
2. The gateway calls order-service.
3. Order-service calls cart-service and waits for the cart.
4. Order-service calls inventory-service and waits for the reserve.
5. If a voucher was sent, order-service calls promotion-service and waits.
6. Order-service calls payment-service and waits for `SUCCEEDED`, `FAILED`, or `PENDING`.
7. On payment success, order-service calls shipping-service and waits for the shipment.

If inventory is down, checkout fails. Waiting is the point: the order should not become `PAID` if stock was not reserved.

Payment `DELAY` is the odd case. Payment-service answers `PENDING` at once. The first HTTP response can still be a pending order. About 2 seconds later, payment-service calls order-service back. That callback is a **webhook**: an HTTP call that one service makes when something finishes.

## What checkout does not wait for

After payment and shipping succeed, order-service writes `order.order.confirmed.v1` to the outbox table, in the same Postgres transaction as the order update. Then it can answer the browser.

Debezium later copies that row to Kafka. Notification, review, and recommendation listen. If Mailpit is slow, the order is still paid. If Kafka is down, the order stays paid, and the email waits until the event can be published.

The same idea appears when a seller lists a product. Catalog-service saves MongoDB, then publishes `catalog.catalog.product.changed.v1`. Search-service updates OpenSearch when it hears that message. Catalog does not wait for search to finish.

## The two paths in one picture

```mermaid
flowchart TD
  Click[Place order] --> Http[HTTP calls that wait]
  Http --> Paid[Browser sees PAID]
  Paid --> Later[Kafka message later]
  Later --> Email[Email, review right, recommendations]
```

## Why both exist

If everything were HTTP, every listener would sit on the checkout request. One slow listener would slow checkout. One down listener could fail a purchase that already took money.

If everything were Kafka, the customer could not know, in the same click, whether stock was reserved. Checkout needs answers.

The ceiling: catalog's product-changed publish is not the same outbox path as orders. If Kafka is down after the Mongo save, search can lag until a later change. Order events are written to the outbox first, so a paid order is not forgotten just because Kafka was briefly down.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestCartClient.java
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/out/kafka/KafkaProductEvents.java
- services/search-service/src/main/java/com/andaru/ecommerce/search/adapter/in/kafka/ProductChangedListener.java
- deploy/debezium/orders-outbox.json
-->
