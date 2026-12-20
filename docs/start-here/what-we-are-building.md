# What we are building

Read first: nothing. This is the first page.

The ecommerce project is a small multi-vendor shop, in the same family as Tokopedia or Shopee. Several sellers can list products. A customer can browse, put one item in a cart, and pay. An admin can approve sellers, hide a listing, and read payouts.

This page names the shop, the roles, and the front door. Later pages explain the technology behind those roles.

## The shop, in one picture of people

A **guest** is anyone who has not logged in. A guest can open the catalog, search, read a product page, see remaining stock, and read reviews. A guest cannot add to a cart or check out.

A **customer** can keep a cart, place an order, see their own orders, and later review a product they bought. The local customer account is `alice` / `alice`. Later pages may call that customer Alice.

A **seller** can list a product and set stock. The local seller account is `bob` / `bob`. In this local shop that account already has the seller role, because the login data was seeded that way. Later pages may call that seller Bob.

An **admin** can open the admin page, approve or reject seller applications, hide a product, and read payouts. The local admin account is `carol` / `carol`. Later pages may call that admin Carol.

Those names are examples. When a page says a customer clicks Checkout, it means a logged-in customer, not a special hidden user.

## What the browser talks to

The storefront is plain HTML and JavaScript, served from the same address as the API: port 8080. That front door is the **gateway**. The browser does not pick among the other programs. It calls the gateway. The gateway forwards the call.

Behind the gateway, the shop is split into small programs called **services**. One service owns products. Another owns stock. Another owns orders. The [map](../big-picture/the-map.md) lists them.

Login is not done by those shop services. Keycloak, on port 8180, checks the password and later issues a **token**: a signed piece of data that proves who you are. After login, the browser sends that token on later requests.

## What this project is, and is not

This is a learning shop. Payment and shipping are stand-ins, not a real bank or a real courier. Money is shown in IDR. Checkout currently accepts only one SKU from one seller.

A **SKU** (stock keeping unit) is the code for one sellable item, such as `DEMO-SKU-1`.

The rest of this site explains how those pieces work: the gateway, the tokens, the databases, Kafka, the checkout saga, and the code that runs those steps.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- frontend/js/app.js
- services/gateway/src/main/resources/application.yml
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- deploy/keycloak/marketplace-realm.json
-->
