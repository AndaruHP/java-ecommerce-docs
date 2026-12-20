# What we are building

Read first: nothing. This is the first page.

java-ecommerce is a small multi-vendor shop, in the same family as Tokopedia or Shopee. Several sellers can list products. A customer can browse, put one item in a cart, and pay. An admin can approve sellers, hide a listing, and read payouts.

This page is for someone who has never opened the shop. You will meet the four kinds of people, then you can click through the storefront if it is running.

## Try this first

These steps assume the shop is already running on your machine. Starting it is a later How-to page. For now, you only need the storefront.

1. Open [http://localhost:8080](http://localhost:8080).
2. Stay logged out. You should see **Guest**, plus **Catalog** and **Search**. You should not see Cart, Orders, Seller, or Admin.
3. Click **Log in**. The shop does not show its own password form. Your browser goes to Keycloak, a separate program that owns accounts and passwords.
4. Log in as `alice` / `alice`. You should come back as Alice, with **Cart** and **Orders**. You should still not see Seller or Admin.
5. Log out. Log in as `bob` / `bob`. You should see **Seller**.
6. Log out. Log in as `carol` / `carol`. You should see **Seller** and **Admin**.

If the catalog is empty, that is normal on a fresh shop. A seller has to list a product first. Bob can do that from the Seller page.

## The shop, in one picture of people

A **guest** is anyone who has not logged in. A guest can open the catalog, search, read a product page, see remaining stock, and read reviews. A guest cannot add to a cart or check out.

**Alice** is the customer. Her password is `alice`. She can keep a cart, place an order, see her own orders, and later review a product she bought.

**Bob** is the seller. His password is `bob`. He can list a product and set stock. In this local shop he already has the seller role, because the login data was seeded that way.

**Carol** is the admin. Her password is `carol`. She can open the admin page, approve or reject seller applications, hide a product, and read payouts.

Those four names are used on every later page. When a page says "Alice clicks Checkout", it means a logged-in customer, not a special hidden user.

## What the browser talks to

The storefront is plain HTML and JavaScript, served from the same address as the API: port 8080. That front door is the **gateway**. The browser does not pick among the other programs. It calls the gateway. The gateway forwards the call.

Behind the gateway, the shop is split into small programs called **services**. One service owns products. Another owns stock. Another owns orders. You do not need the full list yet. The [map](../big-picture/the-map.md) is the next place for that.

Login is not done by those shop services. Keycloak, on port 8180, checks the password and later issues a **token**: a signed piece of data that proves who you are. After login, the browser sends that token on later requests.

## What this project is, and is not

This is a learning shop. Payment and shipping are stand-ins, not a real bank or a real courier. Money is shown in IDR. Checkout currently accepts only one SKU from one seller.

A **SKU** (stock keeping unit) is the code for one sellable item, such as `DEMO-SKU-1`.

The ceiling you will hit as a reader: some later How-to pages are not written yet, so this page does not walk you through Docker and starting every service. If [http://localhost:8080](http://localhost:8080) does not open, the shop is not running. You can still read. You just cannot click yet.

## What to remember

- java-ecommerce is a small multi-vendor shop: guests browse, Alice buys, Bob sells, Carol administers.
- The storefront and the API share one front door: the gateway on port 8080.
- Login happens at Keycloak, not on a password form inside the shop.
- Local accounts are `alice`/`alice`, `bob`/`bob`, and `carol`/`carol`.
- Try the four logins and watch the menu change. That is the fastest way to see the roles.

## Where this was checked

- `frontend/js/app.js` (`renderNav`, `catalogPage`, `searchPage`, `sellerPage`, `adminPage`, login)
- `frontend/index.html`, `frontend/search.html`, `frontend/seller.html`, `frontend/admin.html`
- `services/gateway/src/main/resources/application.yml`
- `services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java`
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/SecurityConfig.java`
- `services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductController.java`
- `deploy/keycloak/marketplace-realm.json`

Verified against java-ecommerce commit `84185d1`.
