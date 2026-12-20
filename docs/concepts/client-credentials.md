# Machine-to-machine auth: client credentials

Read first: [Tokens and JWT](tokens-and-jwt.md), [Authentication and authorization](authentication-and-authorization.md).

## The problem

Checkout must reserve stock, charge payment, and create a shipment. Those APIs require the `service` role. Alice's customer token does not have that role. If order-service forwarded Alice's token, inventory would have to treat a customer as a stock clerk. If those APIs were public, anyone could reserve stock.

## The idea

**Client credentials** is a login grant for a program, not a person. The program sends its client id and secret to Keycloak and receives a machine token. No user password is involved.

## Role in this project

Order-service is the only shop service that requests its own token. The Keycloak client id is `order-service`. The token carries realm role `service`. Order-service uses it to call inventory, payment, shipping, and promotion.

Cart is different. Order-service reads the cart with Alice's token, because the cart belongs to Alice.

Admin-service is different again. It forwards Carol's user token to identity, catalog, and payment.

## How it works here

1. Order-service asks Keycloak for a token with grant `client_credentials`.
2. An HTTP interceptor attaches that token to outbound calls built from the shared `RestClient.Builder`.
3. Inventory reserve and release require `hasRole('service')`.
4. Payment, shipping, and promotion writes do the same.
5. The cart client builds its own `RestClient` so it does not inherit the machine token, then forwards the current user JWT.

```mermaid
flowchart LR
  Order[Order-service] --> Keycloak[Keycloak]
  Keycloak --> Machine[Machine token]
  Machine --> Inventory[Inventory]
  Machine --> Payment[Payment]
  Order --> Cart[Cart with user token]
```

## Important code

The registration name in YAML is `inventory`, even though the Keycloak client id is `order-service`:

```yaml
client:
  registration:
    inventory:
      client-id: order-service
      client-secret: order-service-secret
      authorization-grant-type: client_credentials
```

The cart client opts out on purpose:

```java
RestCartClient(@Value("${cart.base-url}") String baseUrl) {
	// own builder: the auto RestClient.Builder carries inventory client-credentials
	this.http = RestClient.builder().baseUrl(baseUrl).build();
}
```

Any new client that injects the shared builder silently gets the machine token. That is easy to miss.

## Trade-offs

A machine token keeps stock and payment APIs closed to customer tokens. The ceiling: the client secret is a local teaching secret in YAML. The interceptor is global on the shared builder, so cart had to opt out.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/resources/application.yml
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/InventoryOAuth2Config.java
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/http/RestCartClient.java
- services/inventory-service/src/main/java/com/andaru/ecommerce/inventory/adapter/in/web/StockController.java
-->
