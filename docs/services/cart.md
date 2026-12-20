# Cart service

Read first: [Databases per service](../concepts/databases-per-service.md), [Tokens and JWT](../concepts/tokens-and-jwt.md).

Cart-service owns the shopping cart. Each cart belongs to the JWT subject. A cart may hold items from one seller only. Local TTL is 30 minutes.

Port 8086. Redis hash `cart:{ownerId}`.

## Internal flow

Add looks up the SKU on catalog with a public GET. If the cart already has another seller, the add is rejected. Quantity for the same SKU is merged. An empty cart deletes the Redis key. Every write refreshes the 30 minute TTL.

Checkout still accepts only one SKU, even if the cart can hold several SKUs from one seller.

## HTTP API

All of these require `customer`:

- `GET /api/1.0/cart`
- `POST /api/1.0/cart/items`
- `DELETE /api/1.0/cart/items/{sku}`
- `DELETE /api/1.0/cart`

## Events

None.

## Outbound calls

Catalog `GET /api/1.0/products/sku/{sku}`, with no token.

## Important code

```java
public Cart add(String ownerId, String sku, int quantity) {
	var product = catalog.findBySku(sku);
	var updated = carts.find(ownerId).add(sku, quantity, product.sellerId());
	carts.save(updated);
```

The Redis adapter does GET then SET. Concurrent adds can lose an update. That is a known ceiling.

## Related concepts

[Databases per service](../concepts/databases-per-service.md), [Tokens and JWT](../concepts/tokens-and-jwt.md)

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/cart-service/src/main/java/com/andaru/ecommerce/cart/application/CartService.java
- services/cart-service/src/main/java/com/andaru/ecommerce/cart/adapter/in/web/CartController.java
- services/cart-service/src/main/java/com/andaru/ecommerce/cart/adapter/out/redis/RedisCart.java
-->
