# Authentication and authorization

Read first: [Tokens and JWT](tokens-and-jwt.md), [API gateway](api-gateway.md).

## The problem

A shop must answer two different questions. **Authentication** asks who you are. **Authorization** asks whether that person may do this action. A valid login is not enough to reserve stock or approve a seller. A guest may read the catalog and must not check out.

If every service trusted a username in a header, a caller could type someone else's name. If every service stored passwords, the shop would own secrets that belong in a login system.

## The idea

Keycloak owns passwords and roles. After login, the caller sends a signed token. Services check the signature, then read the user id and roles from the token.

Roles in this realm are `customer`, `seller`, `admin`, and `service`. Spring maps them to `ROLE_customer` and the same pattern for the others. Controllers then use `@PreAuthorize`.

## Role in this project

The gateway checks a token on some path families. Each service checks the token again. Ownership uses the token subject `sub`, not the display name.

Local accounts: Alice is `customer`, Bob is `seller`, Carol is `admin`. Order-service's machine account is `service`.

## How it works here

1. The caller sends `Authorization: Bearer <token>`, or sends no token on a public read.
2. The resource server validates signature and issuer `http://localhost:8180/realms/marketplace`.
3. Realm roles become Spring authorities.
4. `@PreAuthorize` accepts or rejects the role.
5. For owned data, the service compares the row's buyer or seller id to `jwt.getSubject()`.

```mermaid
flowchart TD
  Req[Request] --> Token{Token valid?}
  Token -->|no, private path| Unauth[401]
  Token -->|yes| Role{Role allowed?}
  Role -->|no| Forbid[403]
  Role -->|yes| Own{Owns this row?}
  Own -->|no| Forbid
  Own -->|yes| Ok[Handler runs]
```

## Important code

Catalog create requires seller or admin, then stores the seller as `sub`:

```java
@PreAuthorize("hasAnyRole('seller', 'admin')")
public ResponseEntity<ProductResponse> create(
		@AuthenticationPrincipal Jwt jwt, @Valid @RequestBody CreateProductRequest request) {
	var created = products.create(request.name(), request.toSkus(), jwt.getSubject());
```

Order reads refuse another buyer's order with `403`, not with an empty success:

```java
if (order.buyerId() == null || !order.buyerId().equals(buyerId)) {
	throw new OrderNotOwnedException(id);
}
```

Identity approve writes `APPROVED` on the profile. It does not call Keycloak to grant `seller`. Bob can sell because the local realm already seeded that role.

## Trade-offs

Tokens let services authorize without storing passwords. The ceiling: a role change in Keycloak does not rewrite a token that was already issued. The user must log in again. Gateway JWT checks are partial, so a service must not assume the gateway already authorized the call.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/catalog-service/src/main/java/com/andaru/ecommerce/catalog/adapter/in/web/ProductController.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/application/OrderService.java
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- services/identity-service/src/main/java/com/andaru/ecommerce/identity/domain/Profile.java
- deploy/keycloak/marketplace-realm.json
-->
