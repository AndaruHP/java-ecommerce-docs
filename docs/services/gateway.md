# Gateway

Read first: [API gateway](../concepts/api-gateway.md), [Rate limiting](../concepts/rate-limiting.md), [Tokens and JWT](../concepts/tokens-and-jwt.md).

The gateway is the public HTTP door on port 8080. It serves the HTML storefront, forwards `/api/1.0` paths, checks tokens on some path families, and rate-limits requests.

## Role in the shop

The browser never needs catalog's port 8083 for normal shopping. It calls the gateway. The gateway is Spring Cloud Gateway on WebFlux. It is a reverse proxy, not a hexagonal service, and it has no product or order rules.

## Internal flow

1. `RateLimitFilter` runs first. OPTIONS and `/actuator` skip the limit. The key is the JWT `sub` when a token is already present, otherwise the client IP. Local limits are 20 requests per second with a burst of 40. A deny returns `429` ProblemDetail.
2. If the path is in the JWT matcher, the gateway validates the token, except OPTIONS and public GET stock.
3. A route predicate forwards the request to the owning service URI.
4. `Authorization` is forwarded when the caller sent it.
5. The backend service checks the JWT again.

Payment and promotion have no route. Order-service calls them directly.

## Data it owns

No business database. Redis holds rate-limit counters when `gateway.rate-limit.redis` is true.

## HTTP API

Public storefront files: `/`, `/{page}.html` for the known pages, `/css/**`, `/js/**`. The known pages are index, product, search, cart, checkout, orders, order, account, seller, and admin.

Proxied APIs: products, stock, orders, me, seller-applications, cart, reviews, search, recommendations, admin, shipping, notifications.

Gateway JWT matcher: orders, stock, me, seller-applications, cart, admin, shipping, notifications. GET stock stays public. Catalog writes are **not** JWT-checked at the gateway; catalog-service still rejects them.

## Events

None.

## Outbound calls

HTTP proxy to each configured service URI. The gateway has no machine token of its own.

## Important code

```yaml
- id: orders
  uri: ${orders.uri}
  predicates:
    - Path=/api/1.0/orders/**
```

The path chooses the service. The gateway does not inspect the order body.

## Related concepts

[API gateway](../concepts/api-gateway.md), [Rate limiting](../concepts/rate-limiting.md), [Tokens and JWT](../concepts/tokens-and-jwt.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/gateway/src/main/resources/application.yml
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitFilter.java
-->
