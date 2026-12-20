# API gateway

Read first: [Microservices](microservices.md), [Authentication and authorization](authentication-and-authorization.md).

## The problem

Without a front door, the browser would need every service port: 8083 for products, 8081 for stock, 8082 for orders, and so on. CORS, TLS, and login checks would be copied onto every service. A path change would become a frontend change.

## The idea

An **API gateway** is a reverse proxy that owns the public HTTP door. Clients call one host. The gateway matches the path and forwards the request to the service that owns it.

The gateway can also enforce cross-cutting rules: CORS, a first JWT check, and a rate limit. It should not own product or order rules.

## Role in this project

The gateway listens on port 8080. It serves the HTML storefront and proxies `/api/1.0/...`. It is Spring Cloud Gateway on WebFlux, not a hexagonal shop service.

Payment-service and promotion-service have no gateway route. Order-service calls them on 8087 and 8089.

## How it works here

1. A request hits port 8080.
2. The rate-limit filter may reject it with `429`.
3. If the path is in the JWT matcher, the gateway checks the token, except OPTIONS and public GET stock.
4. A route predicate forwards the call to the backend URI.
5. The gateway forwards `Authorization` when the caller sent one.
6. The backend service checks the JWT again. The gateway is not the only trust boundary.

Catalog, search, reviews, and recommendations are **not** in the gateway JWT matcher. Catalog-service still rejects unauthenticated writes.

```mermaid
flowchart TD
  Browser[Browser] --> Limit[Rate limit]
  Limit --> Jwt{Path needs JWT at gateway?}
  Jwt -->|yes| Check[Check token]
  Jwt -->|no| Route[Match path]
  Check --> Route
  Route --> Service[Owning service]
```

## Important code

The JWT matcher is a list of path families, not every API path:

```java
.securityMatcher(ServerWebExchangeMatchers.pathMatchers(
		"/api/*/orders",
		"/api/*/orders/**",
		"/api/*/stock",
		"/api/*/stock/**",
		"/api/*/cart",
		"/api/*/cart/**"))
```

Inside that chain, GET stock is public so a guest product page can show remaining quantity. POST reserve is not public.

CORS allows `http://localhost:8080` and a leftover `http://localhost:3000`. The storefront itself is same-origin on 8080.

## Trade-offs

One door simplifies the browser. The ceiling: gateway JWT coverage is partial. A POST to `/api/1.0/products` is not JWT-checked at the gateway. Catalog-service still returns `401` without a token.

Shipping and notification routes exist, but those services require the `service` role. A browser token is not enough.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/gateway/src/main/resources/application.yml
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitFilter.java
-->
