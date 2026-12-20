!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Logging in from the storefront](../journeys/login-from-storefront.md).

# M46 — Storefront (doors + HTML)

The shop is **same origin on 8080**. Keycloak owns the password form (**authorization code + PKCE**, pattern B). Java services still only see JWTs. There is no password grant in the browser.

## Backend doors

| Door | Why |
| --- | --- |
| `GET /api/1.0/orders` | list orders for `jwt.sub` (`buyerId`) |
| `GET /api/1.0/orders/{id}` and `/saga` | **403** if `buyerId` is not the caller |
| `GET /api/1.0/stock/{sku}` | guests may read remaining stock; PUT/reserve stay protected |
| Gateway pages + `/css/**` `/js/**` | public HTML/JS |
| Gateway routes `shipping`, `notifications` | browser can reach those APIs (the services still enforce roles) |
| Keycloak `storefront` | redirect / web origin / post-logout **`http://localhost:8080`**, PKCE S256 |

CORS also allows `http://localhost:8080` (same origin does not need it; leftover `:3000` stays).

## HTML + JS

Source lives in `frontend/` (not a second repo). The gateway copies it onto the classpath as `static/` at build time.

Pages: catalog, search, product (stock, reviews, recommendations, add to cart), cart, checkout, orders, order + saga + review when **PAID**, account (profile, addresses, apply seller), seller desk (create product + stock), admin (approve/reject, hide, payouts).

Nav shows the current user from the access-token claims (`preferred_username`, realm roles). CSS has **no palette** (layout and borders only). Money and dates use `id-ID` / `Asia/Jakarta`.

**Not in this slice:** password form in Java, BFF cookies, seller order inbox (orders have `buyerId` only), shipping/notification screens (`ROLE_service`).

Login: generate `code_verifier`, send `code_challenge` S256 to Keycloak, exchange `authorization_code` + verifier at the token endpoint, keep tokens in `sessionStorage`. IntelliJ `client.global.set` is not used.

## Why we need it now

A page that calls `GET /orders` or `GET /stock` through 8080 would 404 or 403 before the doors. Listing and ownership make “my orders” safe. PKCE is what a real public storefront client does.

## Alternatives and trade-off

- **Password grant in `login.html`:** faster, not production.
- **Gateway BFF (pattern C):** cookies; later.
- **Keep GET order world-readable:** any customer with a UUID reads someone else's receipt.
- **React:** another stack; the plan is plain HTML + JS.

## Where it lives

- order-service `listForBuyer` / `getForBuyer`
- inventory GET stock permitAll
- gateway YAML + `StorefrontRoutes` + `frontend/`
- `deploy/keycloak/marketplace-realm.json`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd D:\Andaru\projects\java-ecommerce
.\mvnw.cmd -B -pl services/order-service -Dtest=OrderControllerTest,OrderServiceTest test
.\mvnw.cmd -B -pl services/inventory-service -Dtest=StockControllerTest test
.\mvnw.cmd -B -pl services/gateway -Dtest=GatewayRoutingTest,StorefrontDoorsTest test
```

Keycloak only re-imports an empty data dir:

```powershell
docker compose up -d --force-recreate keycloak
```

Then `GET http://localhost:8080/` (gateway running) is the catalog. **Log in** sends you to Keycloak on **8180**, then back with `?code=`.

## Questions

1. Why is PKCE configured on Keycloak, not on order-service?
2. Why 403 (not 404) when Alice opens Bob's order id?
3. Why is GET stock public but reserve still `ROLE_service`?
4. Why is the access token in `sessionStorage` instead of an httpOnly cookie?
