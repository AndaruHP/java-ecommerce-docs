# Try the APIs with the REST Client file

Read first: [Tokens and JWT](../concepts/tokens-and-jwt.md).

## Try this first

Open `marketplace.http` in the ecommerce project. Send the Alice login request at the top. You should get JSON with `access_token`. Later requests read that value. If a later header is empty, the login was not sent, or the token expired.

## How tokens work in this file

1. Send each login block first: Alice, Bob, Carol, and the service client.
2. REST Client stores the response under the request name.
3. Later headers use JSONPath with `$`, for example `{{aliceLogin.response.body.$.access_token}}`.
4. Do not paste the JWT by hand.
5. Access tokens expire after about 5 minutes. Send the login again, then retry.

The storefront uses PKCE. This file uses the password grant so API tests can get a token without a browser.

## What the file covers

- Catalog, stock, identity, cart, orders
- Reviews, search, recommendations
- Admin
- Shipping and notifications through the gateway, with a service token
- Payments on port 8087 and promotions on port 8089, because those two have no gateway route

## A small checkout try

1. Log in as Bob, create `DEMO-SKU-1`, set stock to 20.
2. Log in as Alice, add that SKU to the cart.
3. Send `POST {{gateway}}/api/1.0/orders` with a fresh `Idempotency-Key`.
4. Send the same request again with the same key. You should get the same order id.

## What to remember

- Send the login requests first.
- Reuse tokens from the named login responses.
- Payment and promotion are called on their own ports.
- Refresh or re-login when a token expires.

<!--
Checked files:
- marketplace.http
-->

Verified against ecommerce project commit `98a8686`.
