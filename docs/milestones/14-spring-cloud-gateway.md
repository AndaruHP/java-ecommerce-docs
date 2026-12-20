!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [API gateway](../concepts/api-gateway.md).

# M14 — Spring Cloud Gateway (routes + CORS)

## What it is

Until now the browser (or `curl`) had to know **three ports**: catalog 8083 (was 8080), inventory 8081, order 8082. A real storefront talks to **one host**.

`gateway` (port **8080**) is that host. It is a reverse proxy, not a hexagon:

```
curl  -->  gateway:8080
              |  Path=/api/1.0/products/**  --> catalog:8083
              |  Path=/api/1.0/stock/**     --> inventory:8081
              |  Path=/api/1.0/orders/**    --> order:8082
```

No `Product`, no `Order` in this module. YAML chooses where each path goes. Catalog’s own `server.port` is **8083** so 8080 is free for the edge.

**CORS** lives here too: a page on `http://localhost:3000` may call `http://localhost:8080`. Browsers block that cross-origin unless the gateway answers `Access-Control-Allow-Origin`. Services behind the gateway do not need CORS copies.

JWT / Keycloak is the **next** milestone. This gateway still forwards anonymously.

Spring Cloud **2026.0.0** (Boot 4.2) uses starter `spring-cloud-starter-gateway-server-webflux` and property prefix `spring.cloud.gateway.server.webflux`.

## Why we need it now

Three public ports is three places to put TLS, CORS, and later JWT. One door is the lesson. Inventory’s Resilience4j still protects **order → inventory**; the gateway is for **clients → us**.

## Alternatives and trade-off

- **Nginx / Caddy:** excellent proxies, different config language. The plan stays in Spring YAML.
- **Gateway WebMVC:** Tomcat + virtual threads, same routes. WebFlux is the classic Cloud Gateway (Redis rate limit later).
- **Put CORS on every service:** works until you forget one. One edge policy.
- **Keep catalog on 8080:** then the “front door” is a random extra port. Catalog moved so 8080 means gateway.

## Where it lives

- `services/gateway/` — `GatewayApplication` + `application.yml` only
- root `pom.xml` — module + `spring-cloud-dependencies` 2026.0.0 BOM
- catalog `server.port: 8083`
- CI job `gateway`

Unchanged: domain/application of catalog, inventory, order.

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\gateway
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Start Mongo, Postgres, catalog (8083), inventory (8081), order (8082), then gateway (8080). Call **only 8080**:

```powershell
curl.exe -s "http://localhost:8080/api/1.0/products?page=0&size=20"
curl.exe -s -D - -X OPTIONS -H "Origin: http://localhost:3000" -H "Access-Control-Request-Method: GET" http://localhost:8080/api/1.0/products
```

Direct catalog is still `http://localhost:8083/...` (internal). A frontend should not use that.

## Questions

1. Why does the gateway have no `domain` package?
2. Why move catalog off 8080 instead of putting the gateway on 8083?
3. Why configure CORS on the gateway, not on `ProductController`?
