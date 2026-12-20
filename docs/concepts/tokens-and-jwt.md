# Tokens and JWT

Read first: [Authentication and authorization](authentication-and-authorization.md).

## The problem

After login, the buyer clicks Cart, then Checkout, then Orders. Asking for the password on every click would make the shop unusable. Remembering only "someone is logged in" would let another person pretend to be that buyer.

The shop needs a portable proof of identity that services can check without calling Keycloak on every request.

## The idea

A **token** is a signed piece of data that proves who you are. A **JWT** (JSON Web Token) is the token format this project uses. It is a signed string with a header, a payload of **claims**, and a signature.

Services check the signature against Keycloak's public keys. If the signature is valid, they trust the claims.

Useful claims here:

- `sub` is Keycloak's stable user id. Carts, orders, and seller ids store this value.
- `preferred_username` is the display name, such as `alice`.
- `realm_access.roles` holds roles such as `customer`.

## Role in this project

Every shop service is an OAuth2 resource server. The issuer is the `marketplace` realm. Access tokens expire after about five minutes. The storefront tries one refresh after a `401`. The `.http` file asks you to log in again.

## How it works here

1. Keycloak issues a JWT after login.
2. The browser stores it and sends `Authorization: Bearer <token>`.
3. The gateway or the service checks signature and issuer.
4. A converter maps realm roles to `ROLE_...` and sets the principal name to `preferred_username`.
5. Application code that stores ownership still reads `sub`.

```mermaid
flowchart LR
  Keycloak[Keycloak] --> Jwt[JWT]
  Jwt --> Browser[Browser]
  Browser --> Service[Service]
  Service --> Claims[sub and roles]
```

## Important code

Spring's default JWT converter reads `scope`. This shop maps realm roles instead:

```java
static Collection<GrantedAuthority> realmRoles(Jwt jwt) {
	Map<String, Object> realmAccess = jwt.getClaim("realm_access");
	if (realmAccess == null || !(realmAccess.get("roles") instanceof Collection<?> roles)) {
		return List.of();
	}
	return roles.stream()
			.map(Object::toString)
			.map(role -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + role))
			.toList();
}
```

The principal claim is `preferred_username`. That is only the name Spring shows. Cart and order ownership still use `jwt.getSubject()`.

## Trade-offs

A JWT lets services check identity without a Keycloak round trip on every call, as long as they trust the signature and issuer. The ceiling: a stolen access token works until it expires. Tokens in the storefront live in `sessionStorage`, which page JavaScript can read.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/gateway/src/main/java/com/andaru/ecommerce/gateway/SecurityConfig.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/in/web/OrderController.java
- services/cart-service/src/main/java/com/andaru/ecommerce/cart/adapter/in/web/CartController.java
- deploy/keycloak/marketplace-realm.json
-->
