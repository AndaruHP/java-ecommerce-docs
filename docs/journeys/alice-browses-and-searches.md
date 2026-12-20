# Alice browses and searches

Read first: [What we are building](../start-here/what-we-are-building.md), [CQRS search](../concepts/cqrs-search.md).

## Try this first

If the shop is running:

1. Stay logged out.
2. Open Catalog. You should see products if any exist.
3. Open a product. You should see stock, reviews, and recommendations if those services are running.
4. Open Search and type a word from a product name.
5. Try to add the product to a cart. The page should ask you to log in.

## The starting situation

The visitor can be a guest or Alice. Catalog, inventory, search, review, and recommendation should be running for the full product page.

## The steps

1. The browser opens Catalog and calls `GET /api/1.0/products`.
2. Catalog returns the list. Hidden products are left out.
3. The catalog page also asks for trending recommendations.
4. The product page reads the product, then stock, reviews, and recommendations.
5. Search calls `GET /api/1.0/search?q=...`.
6. Adding to cart requires Alice to log in as a customer.

These reads are public. Checkout is not.

## Diagram

```mermaid
sequenceDiagram
  participant Guest
  participant Gateway
  participant Catalog
  participant Search
  participant Stock
  Guest->>Gateway: GET products
  Gateway->>Catalog: list
  Guest->>Gateway: GET search
  Gateway->>Search: query
  Guest->>Gateway: GET stock
  Gateway->>Stock: remaining
```

## What can go wrong

| Step | What goes wrong | What you see |
| --- | --- | --- |
| Catalog | No products yet | The page says a seller can add one |
| Product | Hidden or unknown id | Not found |
| Search | Empty query | The page asks you to type a query |
| Cart | Guest | Log in as a customer |

<!--
Checked files:
- frontend/js/app.js catalogPage, searchPage, product page
- services/catalog-service SecurityConfig
- services/search-service SecurityConfig
- services/inventory-service StockController
-->

Verified against ecommerce project commit `98a8686`.
