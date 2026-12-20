!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Resilience](../concepts/resilience.md).

# M13 — Resilience4j (retry + circuit breaker)

## What it is

M12’s HTTP call fails the whole `POST /orders` if inventory is down for 50ms. Resilience4j wraps **only** `RestInventoryClient.reserve`:

- **Retry** — connection failures and 5xx (`ResourceAccessException`, `RestClientResponseException`) up to **3** attempts, 100ms apart.
- **Circuit breaker** — if half of the last 6 calls fail (at least 4 calls), the circuit **opens** for 5s. Further calls throw `CallNotPermittedException` immediately (**503**), without hitting inventory.

**Not retried:** `InventoryRejectedException` (409/404) — a business answer, not a blip. Retrying it would hammer a “not enough stock” SKU and could double-reserve if a POST had actually succeeded. Also not retried: `CallNotPermittedException` (circuit already open; three more waits would not help).

Annotations live on the HTTP adapter, not on `OrderService`. The port is still `void reserve(sku, qty)`. Domain does not import Resilience4j.

`CallNotPermittedException` is mapped in `OrderExceptionHandler` (HTTP edge), same idea as 409/502.

## Why we need it now

You felt 502 when inventory was stopped. Retry covers a short outage. The breaker covers a long one: fail fast instead of blocking every checkout on a dead connection. Kafka later hides some of this; until then the sync call needs a seatbelt.

## Alternatives and trade-off

- **Retry 409:** looks “helpful”, oversells and fights optimistic locking.
- **Retry on `OrderService`:** application would depend on Resilience4j; a future Kafka adapter would inherit HTTP retry policy.
- **Spring `@Retryable` only:** no circuit breaker in the same library. The plan named Resilience4j.
- **Timeout + retry on POST:** a timeout after inventory reserved is dangerous (unknown outcome). We retry transport/5xx, and the learning note flags the remaining risk. Idempotent reserve is a later milestone.

## Where it lives

- `order-service/pom.xml` — `resilience4j-spring-boot4` 2.4.0 + `spring-boot-starter-aspectj`
- `RestInventoryClient.reserve` — `@Retry` + `@CircuitBreaker` name `inventory`
- `application.yml` — `resilience4j.retry|circuitbreaker.instances.inventory`
- `OrderExceptionHandler` — 503 circuit open

Unchanged: `Order`, `OrderService` method bodies, inventory-service.

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
```

`InventoryRetryTest` must retry `ResourceAccessException` three times and **not** retry 409.

With inventory **stopped**, POST an order a few times quickly:

```powershell
curl.exe -s -D - -X POST -H "Content-Type: application/json" -d "{\"sku\":\"MUG-RED\",\"quantity\":1}" http://localhost:8082/api/1.0/orders
```

First calls: **502** (after retries, slower). After the breaker opens: **503 Inventory Circuit Open**, fast. Wait 5s, start inventory, POST again: **201** (circuit half-open then closed).

409 with inventory up and stock 0 must still be **one** HTTP call to inventory (no triple reserve).

## Questions

1. Why ignore `InventoryRejectedException` in both retry and the breaker?
2. Why put `@Retry` on `RestInventoryClient`, not `OrderService`?
3. What does the client experience when the circuit is open versus when inventory simply returns 502?
