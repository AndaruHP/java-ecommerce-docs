# HTML storefront

Read first: [Login with PKCE](../concepts/login-pkce.md), [API gateway](../concepts/api-gateway.md).

The storefront is plain HTML and JavaScript. The gateway serves it on port 8080. It logs in with Keycloak PKCE and calls `/api/1.0` on the same origin.

## Internal flow

Login creates a PKCE verifier, redirects to Keycloak, exchanges the code, and stores tokens in `sessionStorage`. API calls send the access token when present. A `401` triggers one refresh. The menu shows Cart and Orders for a logged-in customer, Seller for `seller`, and Admin for `admin`.

Checkout always sends `X-Mock-Payment: SUCCESS` and `X-Mock-Shipping: SUCCESS`, plus a fresh `Idempotency-Key`. Failure and delay are API-only paths.

## Data it owns

No server store. Browser keys include `sf.access`, `sf.refresh`, `sf.id`, and the PKCE verifier and state.

## Calls

Gateway `/api/1.0` with the user token when logged in. Keycloak for authorize, token, and logout. Client `storefront` is public.

## Important code

```javascript
const headers = {
	"Idempotency-Key": crypto.randomUUID(),
	"X-Mock-Payment": "SUCCESS",
	"X-Mock-Shipping": "SUCCESS",
};
```

The storefront never offers the mock failure buttons. Those headers exist so the saga can be driven from `marketplace.http`.

## Related concepts

[Login with PKCE](../concepts/login-pkce.md), [API gateway](../concepts/api-gateway.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- frontend/js/app.js
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/StorefrontRoutes.java
-->
