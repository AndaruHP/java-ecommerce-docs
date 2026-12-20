# CI pipeline

Read first: [How to read these docs](../start-here/how-to-read.md).

## The problem

A shop split into many services can pass a laptop test and still break on the next push. One module can compile while another fails. A formatting drift, a leaked secret, or a broken public browse path can land on `main` if nobody runs the same checks every time.

## The idea

**Continuous integration (CI)** is an automated pipeline that runs those checks on every push and pull request. This project uses GitHub Actions. The workflow file is the contract: which jobs exist, which Java version they use, and which checks are allowed to fail.

## Role in this project

The workflow runs on pushes to `main` and on pull requests. It does not start the full local shop. It starts only the slice each job needs.

## How it works here

1. **Unit tests** run once per service module, on Java 25. The matrix covers all 14 modules. `fail-fast` is off, so one module failure does not cancel the others. A failed test is retried once by the Maven command.
2. **Quality** checks gateway formatting with Spotless and catalog-service with SpotBugs. SonarCloud runs only when `SONAR_TOKEN` is set.
3. **Security** runs Gitleaks in Docker and Trivy against the filesystem.
4. **E2E** starts MongoDB and Keycloak, packages catalog and the gateway, starts those two apps with Redis and Kafka turned off, then runs the browse test.
5. **Image** runs only on a push to `main`. It builds a catalog-service image with Paketo and publishes it to GHCR.

The checkout end-to-end test is not part of this pipeline. CI sets `E2E=true`. It does not set `E2E_CHECKOUT=true`.

```mermaid
flowchart TD
  Push[Push or pull request] --> Unit[Unit tests per module]
  Push --> Quality[Spotless and SpotBugs]
  Push --> Security[Gitleaks and Trivy]
  Push --> E2E[Browse end-to-end]
  Push --> Image{Push to main?}
  Image -->|yes| Paketo[Catalog image to GHCR]
```

## Important code

The unit job is a matrix, not one giant Maven build:

```yaml
strategy:
  fail-fast: false
  matrix:
    module:
      - services/catalog-service
      - services/inventory-service
```

Each module is tested on its own. A catalog failure still leaves the inventory job running.

## Trade-offs

CI proves that each module's tests pass and that a guest can list products through the gateway. It does not prove a full checkout, a Kafka path, or a k6 load run. Those need more services than this pipeline starts.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- .github/workflows/ci.yml
-->
