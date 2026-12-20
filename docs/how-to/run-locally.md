# Run the shop locally with limited RAM

Read first: [The map](../big-picture/the-map.md).

This page is a recipe. Start only the pieces you need for the screen you want to try.

## Try this first

If Docker is installed, start MongoDB and Keycloak, then start catalog-service and the gateway. Open [http://localhost:8080](http://localhost:8080). You should see Catalog. You do not need Kafka or OpenSearch for that first browse.

## What you need

- Java 25
- Docker, for the containers in `compose.yaml`
- The ecommerce project code on your machine

From the ecommerce project root, start the first browse slice on Windows:

```powershell
docker compose up -d mongodb keycloak
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
.\mvnw.cmd -pl services/catalog-service spring-boot:run
```

Use a second terminal for the gateway:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
.\mvnw.cmd -pl services/gateway spring-boot:run
```

If your Java 25 install lives in a different folder, point `JAVA_HOME` at that folder.

## Start only what the scenario needs

| You want to | Containers | Java services |
| --- | --- | --- |
| Browse catalog | MongoDB, Keycloak | catalog, gateway |
| Log in | Keycloak | gateway |
| Use a cart | MongoDB, Redis, Keycloak | catalog, cart, gateway |
| Search | OpenSearch, Kafka, MongoDB | catalog, search, gateway |
| Check out | Postgres, Redis, MongoDB, Keycloak | catalog, inventory, cart, order, payment, shipping, promotion, gateway |
| See the email | the checkout set, plus Kafka, Debezium Connect, Mailpit | checkout services, plus notification |

OpenSearch is capped at 256 MB heap in compose. The full checkout path is the heavy one: several JVMs plus several containers.

## Useful local addresses

- Storefront: [http://localhost:8080](http://localhost:8080)
- Keycloak: [http://localhost:8180](http://localhost:8180)
- Mailpit: [http://localhost:8025](http://localhost:8025)
- Kafka UI: [http://localhost:8085](http://localhost:8085)

## What to remember

- Start a slice, not the whole laptop stack, when RAM is tight.
- Browse needs catalog and the gateway.
- Checkout needs the saga services, including payment on port 8087.
- Email needs Kafka, Debezium, notification, and Mailpit.

<!--
Checked files:
- compose.yaml
- services/*/application.yml
- docs/learning notes for run commands
- .github/workflows/ci.yml
-->

Verified against ecommerce project commit `98a8686`.
