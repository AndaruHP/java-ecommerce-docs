# Bob lists a product and sets stock

Read first: [The map](../big-picture/the-map.md), [CQRS search](../concepts/cqrs-search.md).

## Try this first

If the shop is running:

1. Log in as `bob` / `bob`.
2. Open Seller.
3. Create a product. Use SKU `DEMO-SKU-1`, price `75000.00` IDR, and stock 20.
4. You should see the product on Catalog as a guest.
5. Search may lag for a moment, then find it.

## The starting situation

Bob is logged in with the `seller` role. Catalog-service and inventory-service are running. Search needs Kafka if you want the search index to update.

## The steps

1. Bob submits the seller form.
2. The browser calls `POST /api/1.0/products` through the gateway. Catalog stores the seller id from Bob's token `sub`.
3. Catalog publishes `catalog.catalog.product.changed.v1`.
4. Search-service updates OpenSearch when it hears that event.
5. The browser, or Bob on the seller desk, calls `PUT /api/1.0/stock/DEMO-SKU-1` with the available count.
6. Inventory stores that count in Postgres.

A product can exist with zero stock. The product page asks inventory for the remaining count.

## Diagram

```mermaid
sequenceDiagram
  participant Bob
  participant Gateway
  participant Catalog
  participant Stock
  participant Search
  Bob->>Gateway: create product
  Gateway->>Catalog: save
  Catalog->>Search: product changed
  Bob->>Gateway: set stock
  Gateway->>Stock: PUT stock
```

## What can go wrong

| Step | What goes wrong | What the system does |
| --- | --- | --- |
| Create | Caller is not seller or admin | `403` |
| Create | Invalid body | `400` |
| Search | Kafka lag | Catalog shows the product before search does |

<!--
Checked files:
- frontend/js/app.js sellerPage
- services/catalog-service ProductController
- services/inventory-service StockController
- services/search-service ProductChangedListener
-->

Verified against ecommerce project commit `98a8686`.
