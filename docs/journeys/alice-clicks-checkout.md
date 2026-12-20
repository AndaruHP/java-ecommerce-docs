# What happens when Alice clicks Checkout

Read first: [token](../start-here/glossary.md#token), [JWT](../start-here/glossary.md#jwt), [role](../start-here/glossary.md#role), [gateway](../start-here/glossary.md#gateway). Those words are also defined again on this page, the first time they appear.

This page is for someone who has never seen this shop. You do not need to know the class names. You will follow one purchase, then you can try it.

## Try this first

If the shop is running on your machine:

1. Open [http://localhost:8080](http://localhost:8080).
2. Log in as `alice` / `alice`.
3. Open a product, add it to the cart, and open Checkout.
4. Click **Place order**.
5. You should land on an order page with status `PAID`. Then open Mailpit at [http://localhost:8025](http://localhost:8025). A confirmation email should appear a moment later.

If you cannot run the shop yet, still read the steps. Each step says who does what. The pictures come after the words.

Alice buys one mug from Bob. The rest of this page is that click, slowed down.

## The starting situation

Alice is logged in as a customer. After login, her browser holds a **token**: a signed piece of data that proves who she is. In this project that token is a **JWT** (JSON Web Token). The browser will attach it to later requests.

Bob is a seller. He listed a mug named Demo mug. Its **SKU** (stock keeping unit, the code for one sellable item) is `DEMO-SKU-1`. The price is `75000.00` IDR. Bob also set stock to 20.

Alice added one `DEMO-SKU-1` to her cart. The cart lives in cart-service. Checkout in this project accepts only one SKU from one seller. If her cart were empty, or held two different SKUs, checkout would stop.

These programs need to be running for the happy path: the gateway, Keycloak, cart-service, order-service, inventory-service, payment-service, shipping-service, Postgres, Redis, and Kafka. If Alice types voucher `SAVE10`, promotion-service must be running too. Notification, review, and recommendation services matter after the order is confirmed.

## The steps

### 1. Alice clicks Place order

If Alice is not logged in, the checkout page only says to log in. It does not send a checkout request.

When she submits the form, the browser builds a `POST` to `/api/1.0/orders`. A **POST** is an HTTP request that asks the server to create something. The browser adds:

- `Authorization: Bearer <token>` so the server knows this is Alice
- a fresh `Idempotency-Key`, a unique value made with `crypto.randomUUID()`
- `X-Mock-Payment: SUCCESS`
- `X-Mock-Shipping: SUCCESS`
- `X-Voucher: SAVE10` only if she typed a voucher

The mock headers exist because payment and shipping are stand-ins in this project. The storefront always asks for success. You can send `FAILURE` or `DELAY` yourself with the `.http` file.

The browser sends that request to the **gateway**, the single front door on port 8080. Alice's browser does not call order-service directly.

### 2. The gateway checks the token and the rate limit

The gateway looks at two things before it forwards the request.

First, **rate limiting**. The gateway counts how many API calls this client is making. The local config allows 20 requests per second, with a short burst of 40. If Alice (or anyone sharing that client key) goes over the limit, the gateway answers `429 Too Many Requests` and does not forward the call.

Second, the token. Paths under `/api/1.0/orders` require a valid JWT from Keycloak, the separate program that manages accounts. If the token is missing or invalid, the gateway answers `401` and stops.

The gateway does **not** check that Alice has the `customer` role. A **role** is a label on the account, such as `customer`, `seller`, or `admin`. The gateway only asks: is this a real logged-in token? If yes, it forwards the same request to order-service on port 8082.

### 3. Order-service checks the token again, and the role

Order-service does not trust the gateway blindly. It checks the JWT again. Then it requires the `customer` role.

If Bob, who is a seller, sent the same checkout request with his own token, order-service would refuse it. The buyer id stored on the order is the JWT **subject**: Keycloak's stable id for Alice, not the name she types.

Order-service also requires the `Idempotency-Key` header. Then it starts the checkout work.

### 4. Order-service looks up the idempotency key

An **idempotency key** is a client-chosen name for one attempt. If the same attempt is sent twice, the server should do the work once.

Alice might double-click Place order. The network might retry. Without a key, each request could create a second order and reserve stock twice.

Order-service first checks that the key is present and at most 64 characters. Then it looks the key up. If the key is already stored, order-service returns the existing order and does not read the cart, reserve stock, or charge payment again.

If you try this: place an order, then send the same checkout request again with the **same** key. You should get the same order id, not a second order.

If the key is new, checkout continues.

### 5. Order-service reads Alice's cart

Order-service calls cart-service: `GET /api/1.0/cart`. For this call it forwards **Alice's** token, not a machine token. Cart-service stores each cart under the JWT subject, so it must see Alice.

If the cart has no items, checkout stops with an empty-cart error. If the cart has more than one SKU, checkout stops with a single-SKU error. The code takes the first (and only) line: SKU `DEMO-SKU-1`, quantity 1.

### 6. Order-service builds the order in memory

Order-service creates an `Order` object with a new id, the SKU, the quantity, status `PENDING_PAYMENT`, the optional voucher, and Alice's buyer id. `PENDING_PAYMENT` means the order exists as an intention, but payment has not succeeded yet.

Nothing is saved to the orders database at this moment.

### 7. Order-service reserves stock

Order-service asks inventory-service to reserve 1 unit of `DEMO-SKU-1`: `POST /api/1.0/stock/DEMO-SKU-1/reserve`.

This call does **not** use Alice's token. Inventory reserve and release require the `service` role. Alice is a customer. If her token were forwarded, inventory-service would answer `403`.

Instead, order-service uses **client credentials**: it logs in to Keycloak as the confidential client `order-service` and receives its own machine token. That token has the `service` role. The same machine token is used for payment, shipping, and promotion.

If stock is not enough, inventory-service rejects the reserve. Checkout stops. No order row is written.

Stock is reserved **before** the order is saved. That is a real ceiling of the current code: a crash after reserve and before the later database commit can leave stock reserved with no order. The saga timeout is the later safety net for a stuck payment, not for every crash in this gap.

### 8. If Alice sent a voucher, order-service reserves it

If the order has voucher `SAVE10`, order-service calls promotion-service to reserve that code for this order id.

If promotion-service rejects the voucher, order-service releases the stock it just reserved, then fails the request. If promotion-service is down, it also releases the stock, then fails. The mug is not left reserved for a checkout that cannot continue.

### 9. One database transaction saves the order, the event, the key, and the saga

A **transaction** is a database unit of work that commits completely or not at all. Order-service now opens one Postgres transaction and does four writes together:

1. Save the order row, still `PENDING_PAYMENT`.
2. Write an **event** to the **outbox** table. An event is a recorded fact: here, "this order was placed". The **outbox** is a table in the same database as the order. The topic name stored on that row is `order.order.placed.v1`. The payload is Avro, a compact binary format. Schema Registry must be up, because the Avro bytes are encoded at this moment.
3. Remember the idempotency key and the new order id.
4. Start a **saga**. A saga is a named process that spans several services. The saga row starts as `RUNNING`, last step `RESERVED` (or `VOUCHER` if a voucher was reserved). Its deadline is now plus `saga.timeout`, which is 10 seconds locally.

These four writes commit together so the system cannot remember the order and forget the event, or remember the key and forget the order.

The HTTP reserve in step 7 is **not** inside this transaction. Inventory has its own database.

### 10. Order-service charges payment

Order-service calls payment-service: `POST /api/1.0/payments`, with the order id and the mock outcome (`SUCCESS`, `FAILURE`, or `DELAY`). Payment-service has no gateway route. Customers never call it. Order-service calls it on port 8087 with the machine token.

Payment-service is an in-memory mock. It records a payment, then:

- `SUCCESS` becomes status `SUCCEEDED` immediately
- `FAILURE` becomes status `FAILED` immediately
- `DELAY` stays `PENDING`, and about 2 seconds later a background task marks it `SUCCEEDED`

Payment-service then calls order-service back on port 8082: `POST /api/1.0/orders/payments/webhook`, with header `X-Webhook-Secret`. That webhook does not go through the gateway. Order-service also applies the charge result from the HTTP response of the charge call. Applying the same result twice is safe: if the order is no longer `PENDING_PAYMENT`, order-service ignores the second result.

### 11. Three payment outcomes, then shipping on success

**Success.** Payment status is `SUCCEEDED`. Order-service sets the order to `PAID`. Then it asks shipping-service to create a shipment for this order, SKU, and quantity. The courier name in code is `JNE`. The storefront sent `X-Mock-Shipping: SUCCESS`, so the shipment is created.

After the shipment exists, one more transaction writes a second outbox event, `order.order.confirmed.v1` (JSON this time), and marks the saga `COMPLETED` with last step `SHIPPED`.

Then order-service tries to clear Alice's cart. Cart clear is outside the orders transaction. If Redis fails here, the order is still paid. A retry with the same idempotency key returns the same order.

The HTTP response is `201 Created` with the order body: id, SKU, quantity, status `PAID`, voucher, buyer id.

If you try this on the storefront, this is the moment the browser leaves Checkout and opens the order page. You should see `PAID`.

**Failure.** Payment status is `FAILED`. Order-service **compensates**: it undoes the earlier successful steps. It releases the stock, releases the voucher if there was one, sets the order to `FAILED`, and marks the saga `COMPENSATED` with last step `RELEASED`. No confirmed event is written. The cart is not cleared.

If the charge call itself throws, order-service treats that as payment failure, compensates, and answers with a payment-unavailable error.

**Delay.** Payment status is still `PENDING`. Order-service ignores that pending status, so the order stays `PENDING_PAYMENT` and the saga stays `RUNNING`. The HTTP response still returns, with the pending order. About 2 seconds later, payment-service marks the payment `SUCCEEDED` and sends the webhook. Order-service then follows the success path.

If the webhook never arrives, a timeout job in order-service runs about once a second. When the 10 second deadline has passed and the order is still `PENDING_PAYMENT`, order-service releases stock and voucher, sets the order to `FAILED`, and marks the saga `TIMED_OUT`.

Shipping can also fail after payment succeeded. If shipping-service rejects the shipment, order-service compensates: release stock, release voucher, order `FAILED`, saga `COMPENSATED`. The payment mock is not refunded in this project.

### 12. After the response, other services hear that the order was confirmed

The checkout HTTP call does not wait for email. After the confirmed outbox row is committed, Debezium reads the Postgres write-ahead log and publishes the row to Kafka. **Kafka** is a log of messages. A **topic** is a named stream inside Kafka. Locally, the outbox poller is off (`outbox.poller.enabled: false`). Tests can turn the poller on. Do not run the poller and Debezium together, or the same event is published twice.

Three services listen to `order.order.confirmed.v1`:

- notification-service sends one email to `buyer@marketplace.local` through Mailpit (web UI on port 8025)
- review-service remembers that Alice bought this SKU on this order, so she may review it later
- recommendation-service records the purchase for "bought together" lists

Inventory-service also listens to `order.order.placed.v1`. That listener records the order id in an inbox so a duplicate message is ignored. It does not reserve stock again. Stock was already reserved over HTTP in step 7.

A failed payment does not write `order.order.confirmed.v1`, so no confirmation email is sent.

If you try this: after a successful checkout, refresh Mailpit. You should see one new message. After a failed payment, Mailpit should stay unchanged.

### 13. The browser opens the order page

On success, the storefront reads the new order id and goes to `/order.html?id=...`. That page calls `GET /api/1.0/orders/{id}` and `GET /api/1.0/orders/{id}/saga`. Alice sees the order status and the saga status.

## Diagrams

The first diagram is the happy path: payment succeeds and shipping succeeds. Promotion is left out so the picture stays small. In the diagram, **Order** is order-service, **Cart** is cart-service, **Stock** is inventory-service, **Payment** is payment-service, and **Shipping** is shipping-service. The numbered steps above are the full story.

```mermaid
sequenceDiagram
  autonumber
  participant Alice
  participant Gateway
  participant Order
  participant Cart
  participant Stock
  participant Payment
  participant Shipping
  Alice->>Gateway: POST /orders
  Gateway->>Order: Alice JWT
  Order->>Cart: GET cart
  Cart-->>Order: DEMO-SKU-1
  Order->>Stock: reserve
  Stock-->>Order: reserved
  Note over Order: save order and saga
  Order->>Payment: charge
  Payment-->>Order: SUCCEEDED
  Order->>Shipping: ship
  Shipping-->>Order: created
  Order-->>Alice: 201 PAID
```

The second diagram is only the payment branch. The prose in step 11 already explained each outcome.

```mermaid
flowchart TD
  Charge[Charge payment] --> Result{Payment status?}
  Result -->|SUCCEEDED| Paid[Order PAID, then ship]
  Result -->|FAILED| Failed[Compensate: order FAILED]
  Result -->|PENDING| Wait[Order stays PENDING_PAYMENT]
  Wait --> Later{Webhook or deadline?}
  Later -->|webhook SUCCEEDED| Paid
  Later -->|10s deadline| Timeout[Compensate: saga TIMED_OUT]
```

## What can go wrong

| Step | What goes wrong | What the system does |
| --- | --- | --- |
| Gateway | Too many requests | `429`, request is not forwarded |
| Gateway | Missing or invalid token | `401`, request is not forwarded |
| Order-service | Token is valid but role is not `customer` | Request is refused |
| Order-service | Missing or too-long `Idempotency-Key` | Request is refused |
| Order-service | Same key sent again | Existing order is returned; stock is not reserved again |
| Cart | Empty cart, or more than one SKU | Checkout stops |
| Inventory | Not enough stock, or inventory is down | Checkout stops; retries and a circuit breaker wrap the inventory call |
| Promotion | Voucher rejected or promotion is down | Stock is released; checkout stops |
| Payment | `FAILURE`, or charge throws | Stock and voucher are released; order `FAILED` |
| Payment | `DELAY` | Order stays pending until webhook or 10s timeout |
| Shipping | Shipment rejected or shipping is down | Compensation after payment already succeeded |
| Cart clear | Redis clear fails after `PAID` | Order stays paid; cart may still hold the item |
| Kafka path | Debezium or Kafka is down | Order is still paid; email and the other listeners wait until the event is published |

## Try it yourself

Use the storefront, or the REST Client file `marketplace.http` in the java-ecommerce repo.

Storefront:

1. Start the services listed in the starting situation.
2. Log in as `alice` / `alice`.
3. Open a product Bob already listed, add it to the cart, and open Checkout.
4. Optionally type `SAVE10`, then click **Place order**.
5. You should land on the order page with status `PAID`. Open Mailpit at [http://localhost:8025](http://localhost:8025) and look for the confirmation email.

REST Client:

1. Send the four login requests at the top of `marketplace.http`.
2. Create the demo product as Bob, set stock to 20, add `DEMO-SKU-1` to Alice's cart.
3. Send `POST {{gateway}}/api/1.0/orders` with Alice's token, a fresh `Idempotency-Key`, and the mock headers.
4. Send the same request again with the **same** key. You should get the same order id.
5. To see failure, place a new order with a new key and `X-Mock-Payment: FAILURE`. Stock should come back. No confirmation email should appear.
6. To see delay, use `X-Mock-Payment: DELAY`. The first response can still be `PENDING_PAYMENT`. After about 2 seconds, fetch the order again.

## What to remember

- Checkout is one customer request to the gateway, then a saga inside order-service: read cart, reserve stock, save the order, charge payment, then ship or compensate.
- Alice's token reads her cart. Order-service uses its own machine token for inventory, payment, shipping, and promotion.
- The idempotency key makes a double click or a retry return the same order.
- The order row and the outbox event commit in one database transaction. Kafka publish happens after that commit.
- Payment has three mock outcomes: success, failure, and delay. Delay either finishes by webhook or dies at the 10 second saga deadline.

## Where this was checked

- `frontend/js/app.js` (`checkoutPage`, `api`, `orderPage`, login token storage)
- `services/gateway/src/main/resources/application.yml`
- `services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java`
- `services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitFilter.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/SecurityConfig.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/PaymentWebhookController.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderApi.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/domain/Order.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/domain/Saga.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestCartClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestInventoryClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestPaymentClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestShippingClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestPromotionClient.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/InventoryOAuth2Config.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxOrderEventPublisher.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OrderPlacedMessage.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OrderConfirmedMessage.java`
- `services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/schedule/SagaTimeoutJob.java`
- `services/order-service/src/main/resources/application.yml`
- `services/payment-service/src/main/java/com/andaru/ecommerce/payment/application/PaymentService.java`
- `services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/http/RestOrderWebhook.java`
- `services/payment-service/src/main/resources/application.yml`
- `services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/web/StockController.java`
- `services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/kafka/OrderPlacedListener.java`
- `services/notification-service/src/main/java/com/andaru/ecommerce/notification/adapter/in/kafka/OrderConfirmedListener.java`
- `services/review-service/src/main/java/com/andaru/ecommerce/review/adapter/in/kafka/OrderConfirmedListener.java`
- `services/recommendation-service/src/main/java/com/andaru/ecommerce/recommendation/adapter/in/kafka/OrderConfirmedListener.java`
- `deploy/keycloak/marketplace-realm.json`
- `deploy/debezium/orders-outbox.json`
- `marketplace.http`

Code links (GitHub `main`; some local commits may not be pushed yet):

- [OrderController.java](https://github.com/AndaruHP/java-ecommerce/blob/main/services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java)
- [OrderService.java](https://github.com/AndaruHP/java-ecommerce/blob/main/services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java)
- [checkoutPage in app.js](https://github.com/AndaruHP/java-ecommerce/blob/main/frontend/js/app.js)

Verified against java-ecommerce commit `84185d1`.
