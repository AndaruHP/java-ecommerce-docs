!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Rate limiting](../concepts/rate-limiting.md).

# M39 — Gateway rate limiting (Redis)

## What it is

The gateway is the only public door. A noisy client can still flood catalog GET and drown everyone else. Rate limiting is an **edge** concern, not a catalog rule.

Token bucket in **Redis** (same instance as cart), keyed by JWT `sub` when present, otherwise the remote IP:

```
replenishRate  20 tokens / second
burstCapacity  40 tokens
requestedTokens 1 per request
```

Over the limit: **429** `application/problem+json`, plus `X-RateLimit-*` headers. `/actuator/**` and CORS `OPTIONS` are not limited (probes and preflight must not 429).

Tests do not talk to Redis (`gateway.rate-limit.redis=false`) and inject a one-then-deny limiter. Prod uses Spring Cloud Gateway `RedisRateLimiter` (Lua in Redis).

**Ceiling:** no `X-Forwarded-For` trust (wrong IP if you later put Nginx in front). No per-route quotas. Burst is shared across routes for one key.

## Why we need it now

Browse and checkout load tests are next. Without a bucket, k6 against an open gateway is “how fast can we melt Mongo,” not “how does the shop shed load.”

## Alternatives and trade-off

- **Resilience4j bulkhead on catalog:** protects one JVM, not the edge; every service would copy it.
- **Nginx `limit_req`:** excellent, different config language. The plan stays in Spring + Redis.
- **In-memory Guava bucket:** lost on restart, wrong with two gateway instances.
- **Keycloak throttling logins only:** does not cover anonymous catalog GET.

## Where it lives

- `services/gateway` — `ClientKeyResolver`, `RateLimitFilter`, `RedisRateLimiter` when `gateway.rate-limit.redis=true`
- Redis Compose (already running for cart)
- Gateway tests skip Redis auto-config

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\gateway
.\mvnw.cmd test
```

With Redis + gateway running, drop `replenish-rate` to `1` and `burst-capacity` to `1`, then curl catalog twice quickly — second response **429**.

## Questions

1. Why Redis instead of a `ConcurrentHashMap` on the gateway JVM?
2. Why key by JWT `sub` when the caller is logged in, not only by IP?
3. Why skip `/actuator/health` from the bucket?
