# Login with authorization code and PKCE

Read first: [Tokens and JWT](tokens-and-jwt.md).

## The problem

The storefront is a public browser app. It cannot keep a client secret. If it collected the password, the shop would handle secrets it does not own. If Keycloak sent a login **code** back to the browser with no extra proof, someone who stole that code could try to exchange it for tokens.

## The idea

**Authorization code** login sends the browser to Keycloak. Keycloak owns the password form. After a correct password, Keycloak redirects back with a short-lived code. The client exchanges that code for tokens.

**PKCE** (Proof Key for Code Exchange) adds the extra proof. The browser creates a secret **verifier**, sends a hash of it as the **challenge**, and later sends the original verifier with the code. A stolen code is not enough without the verifier.

## Role in this project

The storefront uses public client `storefront` and PKCE method `S256`. Tokens live in `sessionStorage`. The `.http` file and k6 use the password grant so API tests can get a token without a browser. The storefront JavaScript does not use the password grant.

## How it works here

1. Login creates a random verifier and state, and stores them in `sessionStorage`.
2. The browser hashes the verifier with SHA-256 and encodes it as base64url.
3. The browser goes to Keycloak with `client_id=storefront`, `response_type=code`, the challenge, and `S256`.
4. After login, Keycloak redirects to `http://localhost:8080/` with `code` and `state`.
5. The storefront checks state, then posts the code and verifier to the token endpoint.
6. It stores access, refresh, and id tokens, and clears the verifier.
7. Later API calls send the access token. A `401` triggers one refresh.

```mermaid
sequenceDiagram
  participant Browser
  participant Keycloak
  Browser->>Browser: create verifier and challenge
  Browser->>Keycloak: authorize with challenge
  Keycloak-->>Browser: code
  Browser->>Keycloak: code plus verifier
  Keycloak-->>Browser: tokens
```

## Important code

```javascript
const verifier = randomUrl(48);
const challenge = await sha256Base64Url(verifier);
url.searchParams.set("code_challenge", challenge);
url.searchParams.set("code_challenge_method", "S256");
```

The exchange sends the original verifier, not the challenge:

```javascript
const body = new URLSearchParams({
	grant_type: "authorization_code",
	client_id: CLIENT_ID,
	code,
	redirect_uri: location.origin + REDIRECT_PATH,
	code_verifier: verifier,
});
```

Keycloak hashes the verifier again and compares it to the challenge from the first step. That is the proof.

## Trade-offs

PKCE is the right browser flow for a public client. The ceiling: tokens in `sessionStorage` are readable by JavaScript and die with the tab. There is no backend-for-frontend cookie session. Refresh happens only after a `401`, not on a timer.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- frontend/js/app.js
- deploy/keycloak/marketplace-realm.json
-->
