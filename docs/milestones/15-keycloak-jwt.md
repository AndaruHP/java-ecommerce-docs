!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Authentication and authorization](../concepts/authentication-and-authorization.md).

# M15 — Keycloak and JWT

## What it is

Until now anyone who could reach a port could create products or place orders. **Keycloak** is the identity provider (OIDC). It issues a **JWT** (signed JSON) after login. Each service is a **resource server**: it does not store passwords; it checks the Bearer token’s signature against Keycloak’s keys.

Roles live in the realm `marketplace`: `customer`, `seller`, `admin`. They appear in the token as `realm_access.roles`. Spring’s default converter only reads `scope`, so `SecurityConfig` maps those realm roles to `ROLE_seller` etc.

**Method security** (`@PreAuthorize`) is on the **web adapter**, not on `ProductService`. Domain still does not know Spring Security.

| Who | Can |
|---|---|
| Nobody (guest) | `GET /api/1.0/products` |
| `alice` / customer | `POST /api/1.0/orders` |
| `bob` / seller | `POST /api/1.0/products`, `PUT/GET /stock/{sku}` |
| `carol` / admin | same writes as seller (ownership comes in M17) |

**Ceiling:** `POST /stock/{sku}/reserve` stays **permitAll** so order-service’s RestClient still works. Machine-to-machine JWT is **M17**. Until then that one path is open on purpose.

Gateway JWT-checks **orders and stock** paths only (guest catalog GET stays off the security chain). It **forwards** `Authorization` when present. Services do not trust the gateway blindly — they verify the token again.

## Why we need it now

Three public APIs without identity is a demo shop, not a marketplace. JWT at the edge and on each service is the smallest real OAuth2 shape. identity-service (profiles) is next; it needs a user id from the token.

## Alternatives and trade-off

- **HTTP Basic in each service:** no SSO, passwords in every app.
- **API keys:** fine for machines, not for alice/bob/carol.
- **Gateway-only JWT:** faster, but a leaked internal port bypasses auth. Resource server on every service is zero-trust-lite.
- **Keycloak adapter library:** extra Keycloak-specific JAR. `issuer-uri` is standard OIDC.

## Where it lives

- `compose.yaml` — Keycloak **8180**, realm import
- `deploy/keycloak/marketplace-realm.json` — realm, roles, users, public client `storefront`
- `adapter.in.web/SecurityConfig` — filter chain + role converter (gateway has the WebFlux twin)
- `@PreAuthorize` on controllers
- `spring.security.oauth2.resourceserver.jwt.issuer-uri`

Unchanged: domain, application use cases, inventory reserve contract.

## Verify

```powershell
docker compose up -d
# wait until http://localhost:8180 opens (start-dev is slow the first time)
```

Admin console: `http://localhost:8180` — master admin `admin` / `admin`. Realm **marketplace**.

Token (password grant, learning only):

```powershell
curl.exe -s -X POST http://localhost:8180/realms/marketplace/protocol/openid-connect/token -d "grant_type=password" -d "client_id=storefront" -d "username=bob" -d "password=bob"
```

Copy `access_token`. Catalog GET still anonymous via gateway:

```powershell
curl.exe -s "http://localhost:8080/api/1.0/products?page=0&size=20"
```

Create product without token: **401**. With alice’s token: **403**. With bob’s:

```powershell
curl.exe -s -D - -X POST -H "Authorization: Bearer <bob-token>" -H "Content-Type: application/json" -d "{\"name\":\"Ceramic mug\",\"skus\":[{\"code\":\"MUG-RED\",\"price\":{\"amount\":\"25000.00\",\"currency\":\"IDR\"}}]}" http://localhost:8080/api/1.0/products
```

Alice places orders the same way against `/api/1.0/orders`.

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
```

Repeat for inventory, order, gateway. Tests mock `JwtDecoder`; they do not need Keycloak running.

## Questions

1. Why map `realm_access.roles` yourself instead of using Spring’s default `SCOPE_` authorities?
2. Why is `@PreAuthorize` on `ProductController`, not `ProductService`?
3. Why is reserve still anonymous?
