!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Microservices](../concepts/microservices.md).

# M12 — Service-to-service REST (order → inventory)

## What it is

`order-service` (port **8082**) places an order by calling **inventory-service over HTTP**. That is a synchronous, in-process-of-the-request remote call: order waits until inventory answers.

Hexagon again, with a **second outbound port**:

```
HTTP  -->  OrderController  -->  OrderService  -->  OrderRepository (port)
             adapter in            application           ^
                                                         |
                                          InMemoryOrderRepository

                           OrderService  -->  InventoryClient (port)
                                                    ^
                                                    |
                                          RestInventoryClient
                                          POST /api/1.0/stock/{sku}/reserve
```

`OrderService` does not import `RestClient`. It calls `inventory.reserve(sku, quantity)`, then `orders.save`. If inventory returns 4xx, `RestInventoryClient` throws `InventoryRejectedException` and **no order is stored**.

One line per order (`sku` + `quantity`). Several SKUs in one checkout would reserve the first and fail the second with no rollback — that is a saga later, not this milestone. Orders live in a `HashMap` (same shortcut catalog used in M1). The lesson is the HTTP client, not another database.

`RestClient` (Spring 6.1 / Boot 4) is the blocking HTTP API. `inventory.base-url` defaults to `http://localhost:8081`.

No Resilience4j yet: if inventory is down, the client throws and the API returns **502 Inventory Unavailable**. Retry and circuit breaker are the next milestone.

## Why we need it now

A marketplace order that does not touch stock is a lie. Before Kafka, the honest version is: during `POST /orders`, talk to inventory. You will feel the cost (latency, 409, 502) that async messaging later tries to hide.

## Alternatives and trade-off

- **Call inventory from the catalog process:** one JVM, no HTTP. Not two services.
- **OpenFeign:** interface + annotation, extra Spring Cloud. `RestClient` is already in Boot.
- **WebClient / HTTP interface:** reactive or a bit more magic. We stay blocking, same as MVC.
- **Shared Java module of DTOs:** couples deploy cycles. Order duplicates the tiny `{ "quantity": 2 }` JSON. That is correct for services.

## Where it lives

```
services/order-service/
  domain/Order
  application/OrderService, InventoryRejectedException
    port/OrderRepository, InventoryClient
  adapter/in/web/
  adapter/out/memory/InMemoryOrderRepository
  adapter/out/http/RestInventoryClient
```

Root `pom.xml` `<modules>` includes `order-service`. CI has a third job.

## Verify

Start **inventory** first (Compose Postgres + port 8081), then order:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

```powershell
# stock must exist
curl.exe -s -X PUT -H "Content-Type: application/json" -d "{\"available\":10}" http://localhost:8081/api/1.0/stock/MUG-RED

# place order
curl.exe -s -D - -X POST -H "Content-Type: application/json" -d "{\"sku\":\"MUG-RED\",\"quantity\":2}" http://localhost:8082/api/1.0/orders

# inventory should now show 8
curl.exe -s http://localhost:8081/api/1.0/stock/MUG-RED

# too many -> 409 from order (inventory rejected)
curl.exe -s -D - -X POST -H "Content-Type: application/json" -d "{\"sku\":\"MUG-RED\",\"quantity\":99}" http://localhost:8082/api/1.0/orders
```

Stop inventory, POST an order: **502**. Restart inventory: 201 again.

`domain` has zero Spring and zero `RestClient` imports.

## Questions

1. Why is `InventoryClient` a port in `application`, not a class next to `OrderController`?
2. What is lost if `reserve` succeeds and `orders.save` then fails? (We do not fix that here.)
3. Why 502 when inventory is down, instead of pretending the order succeeded?
