# Load tests with k6

Read first: [Rate limiting](../concepts/rate-limiting.md), [Optimistic locking](../concepts/optimistic-locking.md).

## The problem

A single click can succeed while 20 buyers fighting over 5 units of stock cannot. A browse page can feel fine until search and recommendations are hit together. Those questions need many requests, not one manual call.

## The idea

**k6** is a load-test tool. A script describes virtual users, duration, and the HTTP calls they make. Thresholds say which failure rate or latency is still acceptable.

## Role in this project

Three scripts live under `load/k6/`. They call the gateway on port 8080. CI does not run live k6. A gateway unit test only checks that the script files still contain the expected paths and headers.

## How it works here

1. **browse.js** uses 5 virtual users for 30 seconds. Each loop GETs product list, search for `mug`, trending recommendations, and a SKU lookup. It sleeps 1 second. Thresholds: failed requests under 5%, p95 under 800 ms.
2. **checkout.js** uses a constant arrival rate of 2 checkouts per second for 20 seconds. Setup logs in as Alice with the password grant. Each loop adds the SKU to the cart, then posts an order with a fresh `Idempotency-Key`. Cart `409` and order `201`, `409`, or `400` are accepted. Threshold: p95 under 2000 ms.
3. **flash-sale.js** uses 20 virtual users and 20 shared iterations. Setup logs in as Bob, sets stock to 5, and fetches a machine token. Each iteration reserves quantity 1. Status `200` or `409` is accepted. Counters record reserved and rejected.

Default SKU is `MUG-RED`. Default base URL is `http://localhost:8080`.

Browse needs the gateway and the services those GETs hit. Checkout needs cart, order, inventory, payment, and shipping. Flash sale needs inventory and Keycloak.

## Important code

Flash sale is a stock-contention script, not a full checkout:

```javascript
const response = http.post(
	`${BASE}/api/1.0/stock/${SKU}/reserve`,
	JSON.stringify({ quantity: 1 }),
	{ headers: { Authorization: `Bearer ${data.service}` } }
);
```

The machine token is required because reserve is a `service` call. Optimistic locking is what turns the extra reserves into `409`.

## Trade-offs

k6 uses the password grant for Alice and Bob. The storefront itself uses PKCE. The load scripts take the shorter test path.

CI only proves the scripts still exist and still mention the right endpoints. A live run needs a running shop and a local k6 install.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- load/k6/browse.js
- load/k6/checkout.js
- load/k6/flash-sale.js
- load/k6/config.js
- services/gateway/src/test/java/com/andaru/ecommerce/gateway/K6ScriptsTest.java
-->
