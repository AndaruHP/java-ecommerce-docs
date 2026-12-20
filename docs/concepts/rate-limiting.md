# Rate limiting at the gateway

Read first: [API gateway](api-gateway.md), [Tokens and JWT](tokens-and-jwt.md).

## The problem

A public HTTP door can be flooded. A loop of catalog or checkout calls can exhaust MongoDB, Redis, or a service thread pool. The shop needs a cap at the edge, before those calls fan out.

## The idea

A **rate limit** is a cap on how many requests a client may send in a short time. This gateway uses a **token bucket**. The bucket holds tokens. Each request spends one token. Tokens refill at a steady rate. A burst can spend several tokens at once, up to the bucket size. An empty bucket means `429 Too Many Requests`.

## Role in this project

The limiter lives in Redis so the count is shared. Local settings: refill 20 tokens per second, burst 40, one token per request. OPTIONS and `/actuator` skip the limit.

The key is JWT `sub` when the exchange already has a JWT principal. Otherwise the key is the remote IP.

## How it works here

1. The filter runs early on the gateway.
2. If the Redis limiter bean is missing, the filter lets the request through.
3. The filter resolves the client key.
4. Redis decides whether the bucket named `api` for that key still has a token.
5. Rate-limit headers are copied onto the response.
6. A deny writes ProblemDetail `429` and does not forward the call.

```mermaid
flowchart TD
  Req[Request] --> Skip{OPTIONS or actuator?}
  Skip -->|yes| Pass[Forward]
  Skip -->|no| Bucket{Token left?}
  Bucket -->|yes| Pass
  Bucket -->|no| Deny[429]
```

## Important code

```java
return keys.resolve(exchange)
		.defaultIfEmpty("unknown")
		.flatMap(key -> rateLimiter.isAllowed("api", key))
		.flatMap(response -> {
			if (!response.isAllowed()) {
				return deny(exchange);
			}
			return chain.filter(exchange);
		});
```

The route id passed to the limiter is always `"api"`. One bucket covers every path for that key. There is no separate checkout quota.

## Trade-offs

An edge limit protects the shop from a simple flood. The ceiling: public catalog GET often sits outside the JWT matcher, so a logged-in browser can still be keyed by IP. There is no trusted `X-Forwarded-For`. If Redis is down and the limiter bean is absent, limiting is skipped.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitFilter.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/ClientKeyResolver.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/RateLimitConfig.java
- services/gateway/src/main/resources/application.yml
-->
