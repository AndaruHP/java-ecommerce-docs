# End-to-end tests and container images

Read first: [CI pipeline](ci-pipeline.md), [API gateway](../concepts/api-gateway.md).

## The problem

A unit test can pass while the gateway cannot reach catalog. A packaged JAR can run on a laptop and still be hard to ship. The project needs one check that starts real processes, and one way to build a container image.

## The idea

An **end-to-end test** calls the running shop from the outside, through HTTP. A **container image** packages a service so another machine can run it without a local Maven tree.

## Role in this project

CI always runs the browse end-to-end test. The checkout end-to-end test stays off unless `E2E_CHECKOUT=true`. On `main`, CI builds and publishes a catalog-service image.

## How it works here

1. The e2e job starts MongoDB and Keycloak with Compose.
2. It waits until Mongo answers ping and Keycloak serves the `marketplace` realm.
3. It packages catalog-service and the gateway, skipping tests.
4. Catalog starts with Redis cache and Kafka events turned off. The gateway starts with Redis rate limiting turned off.
5. The job waits for `/actuator/health` on ports 8083 and 8080.
6. `BrowseE2ETest` runs only when `E2E=true`. It calls `GET http://localhost:8080/api/1.0/products` and expects status `200` plus `items` and `page` in the body.
7. `CheckoutE2ETest` runs only when `E2E_CHECKOUT=true`. It posts to cart and orders with no token and expects `401`.
8. On a push to `main`, the image job logs in to GHCR and runs `spring-boot:build-image` for catalog-service. The image name includes the commit SHA.

```mermaid
flowchart TD
  Compose[MongoDB and Keycloak] --> Catalog[Catalog :8083]
  Compose --> Gateway[Gateway :8080]
  Catalog --> Browse[GET /api/1.0/products]
  Gateway --> Browse
```

## Important code

The browse test is a guest HTTP call through the gateway:

```java
var response = client.send(
		HttpRequest.newBuilder(URI.create("http://localhost:8080/api/1.0/products"))
				.GET()
				.build(),
		HttpResponse.BodyHandlers.ofString());
assertEquals(200, response.statusCode());
```

The test never talks to catalog's port. If the gateway route is broken, this test fails.

## Trade-offs

The CI e2e slice is browse, not checkout. Redis, Kafka, inventory, and payment are not started in that job.

Paketo image builds are slow on a first pull. Local development still uses `spring-boot:run`. Only catalog-service gets a published image from `main`.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- .github/workflows/ci.yml
- e2e/src/test/java/com/andaru/ecommerce/e2e/BrowseE2ETest.java
- e2e/src/test/java/com/andaru/ecommerce/e2e/CheckoutE2ETest.java
-->
