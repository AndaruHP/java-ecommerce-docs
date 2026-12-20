!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Cart service](../services/cart.md).

# M25 — cart-service (Redis)

## What it is

A marketplace checkout is not “type a SKU in POST /orders.” The customer **adds products**, then **pays what is in the cart**.

`cart-service` (port **8086**) holds that bag in **Redis**, keyed by the JWT `sub`. Redis **TTL** (default 30 minutes, sliding on write) drops abandoned carts. **One seller per cart**: adding a SKU from a second shop is **409**. That keeps one checkout = one order = one saga (M26).

```
HTTP  -->  CartController  -->  CartService  -->  CartRepository (port)
             adapter in           application         ^
                                                      |
                                           Redis hash cart:{sub}
                           CartService  -->  CatalogClient.findBySku
                                                    ^
                                                    |
                                      GET /api/1.0/products/sku/{code}
```

Catalog grew `GET /products/sku/{code}` so the cart can stamp `sellerId` itself. The client does not send a seller id (that would be a lie).

Checkout: `POST /api/1.0/orders` with **Idempotency-Key only**. `order-service` loads the cart (user JWT forwarded), rejects an empty bag, **reserves the single SKU**, then best-effort `DELETE` the cart. Several SKUs in one cart are allowed to sit there, but checkout of more than one SKU is **409** — HTTP reserve of line 2 after line 1 has no rollback (M12). That is the saga, not this milestone.

**Ceiling:** GET+SET on the Redis hash is not atomic under two parallel adds. Price is not snapshotted on the cart (looked up at add only for seller). Cart HTTP from order uses a **plain** `RestClient` so it does not steal inventory’s client-credentials interceptor.

## Why we need it now

The saga (next) starts from a stable “what the customer meant to buy.” A request body with a SKU skips the shop rule that makes one order one seller.

## Alternatives and trade-off

- **Cart in order-service Postgres:** one DB, but TTL is a job, not `EXPIRE`.
- **Trust `sellerId` from the browser:** smaller, and the single-seller rule is then a suggestion.
- **Multi-SKU order now:** needs compensating reserve; that is M26’s problem, not a bigger cart.

## Where it lives

- `services/cart-service` — hexagon, Redis adapter, port 8086
- `compose.yaml` — `redis` 6379
- Catalog — `findBySku`
- Order — `CartClient`; `POST /orders` has no SKU body
- Gateway — `/api/1.0/cart/**` JWT
- CI job `cart-service`

## Verify

```powershell
docker compose up -d redis
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\cart-service
.\mvnw.cmd test
cd ..\order-service
.\mvnw.cmd test "-Dtest=OrderServiceTest,OrderControllerTest"
cd ..\gateway
.\mvnw.cmd test
```

With Keycloak + catalog + cart + gateway up, alice:

```powershell
curl.exe -s -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d "{\"sku\":\"MUG-RED\",\"quantity\":1}" http://localhost:8080/api/1.0/cart/items
curl.exe -s -H "Authorization: Bearer <token>" http://localhost:8080/api/1.0/cart
```

A second seller’s SKU must be **409**. `POST /api/1.0/orders` with `Idempotency-Key` uses that cart.

## Questions

1. Why is the Redis key the JWT `sub`, not `preferred_username`?
2. Why does checkout refuse two SKUs even though the cart may hold them?
3. Who looks up `sellerId` — the browser, or cart-service via catalog?
