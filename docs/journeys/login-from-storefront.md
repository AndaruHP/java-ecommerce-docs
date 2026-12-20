# Logging in from the storefront

Read first: [Login with PKCE](../concepts/login-pkce.md), [Tokens and JWT](../concepts/tokens-and-jwt.md).

## Try this first

If the shop is running:

1. Open [http://localhost:8080](http://localhost:8080) as a guest.
2. Click **Log in**.
3. You should see Keycloak, not a password form inside the shop.
4. Log in as `alice` / `alice`.
5. You should return to the shop. The menu should show Alice, Cart, and Orders.

## The starting situation

You are a guest. The browser has no access token. Keycloak is running on port 8180. The gateway is running on port 8080.

## The steps

1. You click **Log in**. The storefront starts PKCE login.
2. The browser stores a verifier and state in `sessionStorage`.
3. The browser goes to Keycloak with client `storefront` and a S256 challenge.
4. You type the username and password on Keycloak.
5. Keycloak redirects back to the shop with a code.
6. The browser exchanges the code and verifier for tokens.
7. The storefront saves the tokens and shows the logged-in menu.

Later API calls send `Authorization: Bearer <token>`. If a call returns `401`, the storefront tries one refresh.

## Diagram

```mermaid
sequenceDiagram
  participant You
  participant Shop
  participant Keycloak
  You->>Shop: Log in
  Shop->>Keycloak: authorize
  Keycloak-->>Shop: code
  Shop->>Keycloak: exchange code
  Keycloak-->>Shop: tokens
```

## What can go wrong

| Step | What goes wrong | What you see |
| --- | --- | --- |
| Keycloak | Wrong password | Keycloak refuses login |
| Return | State does not match | Login does not finish |
| Token call | Exchange fails | An error on the shop page |
| Later API | Access token expired | Storefront tries refresh, then asks you to log in again |

<!--
Checked files:
- frontend/js/app.js
- deploy/keycloak/marketplace-realm.json
-->

Verified against ecommerce project commit `98a8686`.
