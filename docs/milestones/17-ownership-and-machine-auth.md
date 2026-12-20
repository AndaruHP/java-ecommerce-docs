!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Client credentials](../concepts/client-credentials.md).

# M17 — Ownership and machine auth

## What it is

Two holes from M15/M16:

1. Any seller could create a product, but the document had **no owner**. Multi-vendor needs `sellerId`.
2. `POST /stock/{sku}/reserve` was **permitAll** so order-service’s RestClient worked. Anyone who could reach 8081 could drain stock.

**Ownership:** `Product` stores `sellerId` = JWT `sub` (Keycloak subject), stamped in `ProductController`, not typed by the client. Catalog does not call identity-service. Old Mongo docs without the field map to `"unknown"`.

**Machine auth:** confidential client `order-service` (secret `order-service-secret`) uses the **client credentials** grant. Service account user `service-account-order-service` has realm role `service`. `RestClient` adds a Bearer token via `OAuth2ClientHttpRequestInterceptor`. Inventory `@PreAuthorize("hasRole('service')")` on reserve. Alice’s user JWT gets **403** on reserve; no token is **401**.

User JWT (alice places an order) and machine JWT (order→inventory) are **different tokens**. Order-service is both a resource server (alice) and an OAuth2 client (inventory).

## Why we need it now

A marketplace without owners is a shared catalog. A reserve endpoint without a machine identity is an unauthenticated write. Client credentials is the smallest S2S OAuth2 shape.

## Alternatives and trade-off

- **`sellerId` = identity `profile.id`:** catalog would HTTP-call identity on every create. JWT `sub` is already unique and on the token.
- **Forward alice’s JWT to inventory:** inventory would see a customer, not a service. Reserve would need `hasRole('customer')`, and any customer could curl reserve.
- **Shared secret header:** simpler, not OAuth2, another secret to invent.
- **mTLS:** right for later, heavier than a token.

**Ceiling:** approve seller still does not grant `ROLE_seller` in Keycloak. Product **update/delete** by owner is not in this milestone — we only stamp and return `sellerId`. Learning secret is in YAML/realm JSON (not production).

Keycloak has **no data volume**. Recreate the container so the new client is imported:

```powershell
docker compose up -d --force-recreate keycloak
```

## Where it lives

- `Product.sellerId` + `ProductDocument` + `POST /products` uses `jwt.getSubject()`
- `deploy/keycloak/marketplace-realm.json` — role `service`, client `order-service`
- `InventoryOAuth2Config` — client-credentials manager + RestClient interceptor (`inventory.oauth2=true`)
- `StockController.reserve` — `hasRole('service')`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd test
```

Repeat for inventory and order. Recreate Keycloak, then:

```powershell
# machine token
curl.exe -s -X POST http://localhost:8180/realms/marketplace/protocol/openid-connect/token -d "grant_type=client_credentials" -d "client_id=order-service" -d "client_secret=order-service-secret"
```

Reserve without that token: **401**. With alice’s password-grant token: **403**. With the machine token: **200** (if stock exists). Create a product as bob; JSON has `"sellerId"` equal to bob’s `sub`.

## Questions

1. Why stamp `sellerId` from `sub` instead of trusting a field in `CreateProductRequest`?
2. Why is the machine token not alice’s JWT?
3. Why `AuthorizedClientServiceOAuth2AuthorizedClientManager` instead of the servlet default manager?
