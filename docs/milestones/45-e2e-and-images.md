!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [End-to-end tests and images](../operations/e2e-and-images.md).

# M45 — E2E in CI and Paketo images (GHCR)

## What it is

Unit tests and Testcontainers prove **one service**. E2E proves the **door**: a guest hits the gateway and catalog answers.

The reliable suite is **browse**: Compose **mongodb** + **keycloak** (JWT beans still load the issuer), then `spring-boot:start` catalog and gateway with **Redis and Kafka off**. Gateway pins Maven JMX **9002** so `start` does not steal catalog’s default **9001**. `GET /api/1.0/products` through port **8080** must be **200** with a JSON page (`items`, `page`). An empty catalog is still a pass.

Checkout E2E is a second class, enabled only when `E2E_CHECKOUT=true`. It needs cart, order, Keycloak tokens, Postgres, Redis. CI does **not** set that flag. The class still documents the paths (`/api/1.0/cart`, `/api/1.0/orders`) and, if you opt in, checks that anonymous POST is **401**.

Images: catalog is the pattern. `spring-boot:build-image` uses **Paketo** (`BP_JVM_VERSION=25`). The process in the image is the Cloud Native Buildpacks **non-root** user (`cnb`), not `root`. Local `publish` is **false**. CI job `image-catalog` runs **on `main` only**, tags `ghcr.io/andaruhp/java-ecommerce/catalog-service:$GITHUB_SHA`, and publishes. No `git push` from this milestone; GHCR only exists after `main` is on GitHub.

**Ceiling:** no image for every service, no Trivy on the built image yet, no full checkout saga in CI, no k6 in this job.

## Why we need it now

M43–M44 made CI read code and CVEs. Without a browse check, a broken gateway route still looks green. The image is what Kubernetes (M47) will run; a fat jar on the laptop is not that.

## Alternatives and trade-off

- **Full checkout in CI:** honest, and it pulls Keycloak + Postgres + Mongo + Redis + Kafka + six JVMs. Flakes teach the wrong lesson.
- **Testcontainers for the whole shop:** possible, heavier than Compose we already have.
- **Dockerfile + `java -jar`:** we would own a JRE and a user. Paketo is the pattern the plan named.
- **Push images from the laptop:** needs a GHCR token in the shell. CI on `main` is the only publisher.

## Where it lives

- `e2e` Maven module — `BrowseE2ETest`, `CheckoutE2ETest`, `E2ePipelineTest`
- CI jobs `e2e` and `image-catalog`
- catalog `spring-boot-maven-plugin` `<image>`

## Verify

File tests (always):

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd D:\Andaru\projects\java-ecommerce
.\mvnw.cmd -B -pl e2e test
```

Live browse (Mongo + Keycloak up, catalog and gateway started with Redis/Kafka off):

```powershell
$env:E2E = "true"
$env:CATALOG_CACHE_REDIS = "false"
$env:CATALOG_EVENTS_KAFKA = "false"
$env:GATEWAY_RATE_LIMIT_REDIS = "false"
# terminals: catalog on 8083, gateway on 8080
.\mvnw.cmd -B -pl e2e -Dtest=BrowseE2ETest test
```

Do **not** run `spring-boot:build-image` on the laptop unless you want a multi-minute Paketo pull. That command belongs in CI.

## Questions

1. Why is browse always on in CI and checkout behind `E2E_CHECKOUT`?
2. Why start Keycloak even though GET products is `permitAll`?
3. Why is the catalog image published only from `main`, not from a PR?
