# Microservices and why split at all

Read first: [What we are building](../start-here/what-we-are-building.md).

## The problem

A shop has several jobs: products, stock, carts, checkout, login profiles, search, mail. If one program owned all of them, a change to search could break checkout. A restart to fix mail could take the catalog down with it. One database would mix documents, stock rows, and carts that want different stores.

A single program is simpler to start. The cost shows up when jobs need different data, different deploy timing, or different failure behavior.

## The idea

A **microservice** is a small program with one job. In these docs the usual word is **service**. Catalog-service owns products. Inventory-service owns stock. Order-service owns checkout. Each service can keep its own data.

The shop still needs one front door. That door is the **gateway**. The browser talks to the gateway. The gateway forwards the call to the service that owns the path.

## Role in this project

The ecommerce project is a gateway plus 13 services. The split follows jobs, not screens. The product page in the browser still looks like one shop. Behind that page, catalog, inventory, review, and recommendation each answer a different call.

Payment and promotion are not on the gateway. Order-service calls them directly. That is still a service split: those programs have their own ports and their own Postgres databases.

## How it works here

1. The browser opens the storefront on port 8080.
2. The gateway looks at the path, such as `/api/1.0/products`.
3. The gateway forwards the request to the service that owns that path.
4. That service reads its own store and answers.
5. The gateway returns that answer to the browser.

Checkout uses the same front door, then order-service calls other services. Some of those calls wait. Some later work uses Kafka.

```mermaid
flowchart TD
  Browser[Browser] --> Gateway[Gateway]
  Gateway --> Catalog[Catalog]
  Gateway --> Cart[Cart]
  Gateway --> Order[Order]
  Order --> Inventory[Inventory]
  Order --> Payment[Payment]
  Catalog --> Mongo[(MongoDB)]
  Cart --> Redis[(Redis)]
  Order --> Postgres[(Postgres)]
```

## Important code

The gateway does not contain product rules. It maps a path to a backend URI:

```yaml
- id: catalog
  uri: ${catalog.uri}
  predicates:
    - Path=/api/1.0/products/**
- id: orders
  uri: ${orders.uri}
  predicates:
    - Path=/api/1.0/orders/**
```

That is the split in config form. Catalog listens on 8083. Order listens on 8082. The browser never needs those ports for normal shopping.

## Trade-offs

The split lets payment stay a stand-in without rewriting the catalog. Search can use OpenSearch while products stay in MongoDB. Email can happen after the order is already paid.

The cost is real. A purchase needs several programs running. There is no service discovery. Local ports are fixed in config. A failure in one collaborator can fail checkout even when catalog is healthy.

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/gateway/src/main/resources/application.yml
- pom.xml
- services/*/src/main/resources/application.yml
-->
