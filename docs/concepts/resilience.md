# Resilience: retries and circuit breakers

Read first: [Client credentials](client-credentials.md), [Optimistic locking](optimistic-locking.md).

## The problem

Order-service calls inventory over HTTP. Networks blip. A service restarts. If checkout retries forever, the buyer waits and inventory gets a storm of calls. If checkout never retries, one brief blip fails a purchase that would have worked.

A business rejection, such as "not enough stock", is not a blip. Retrying it does not create stock.

## The idea

**Resilience** here means two Resilience4j tools.

A **retry** repeats a failed call a few times. A **circuit breaker** stops calling a service that is failing a lot, waits, then tries again later.

The breaker has three moods. Closed: calls go through. Open: calls fail fast. Half-open: a trial call is allowed after a wait.

## Role in this project

Only the inventory HTTP client is wrapped. Reserve and release both have `@Retry` and `@CircuitBreaker` named `inventory`. Payment, shipping, promotion, and cart clients are not wrapped the same way.

## How it works here

1. Checkout calls inventory to reserve stock.
2. A retryable failure is tried again, up to 3 attempts, with a 100 ms wait.
3. Retry ignores `InventoryRejectedException` and `CallNotPermittedException`.
4. The breaker watches a window of 6 calls, needs at least 4 calls, and opens at 50% failure.
5. An open circuit fails fast for 5 seconds.
6. An open circuit becomes HTTP `503` with title `Inventory Circuit Open`.

```mermaid
flowchart TD
  Call[Call inventory] --> Ok{Success?}
  Ok -->|yes| Done[Continue checkout]
  Ok -->|no| Retry{Retries left?}
  Retry -->|yes| Call
  Retry -->|no| Open{Circuit open?}
  Open -->|yes| FastFail[Fail fast]
  Open -->|no| Fail[Checkout fails]
```

## Important code

```java
@Retry(name = "inventory")
@CircuitBreaker(name = "inventory")
public void reserve(String sku, int quantity) {
	restClient
			.post()
			.uri("/api/1.0/stock/{sku}/reserve", sku)
			.body(new ReserveBody(quantity))
			.retrieve()
			.onStatus(HttpStatusCode::is4xxClientError, (request, response) -> {
				throw new InventoryRejectedException(sku, response.getStatusCode().value());
			})
			.toBodilessEntity();
}
```

A `4xx` becomes `InventoryRejectedException` before retry can treat it as a transport failure. That is how "not enough stock" and "concurrent update" stay business answers.

## Trade-offs

Retries hide brief blips. A circuit breaker protects a sick service. The ceiling: retrying POST reserve after a timeout can double-reserve if the first call actually succeeded. There is no separate timeout limiter in that YAML. Breaker state is per order-service process.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestInventoryClient.java
- services/order-service/src/main/resources/application.yml
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderExceptionHandler.java
-->
