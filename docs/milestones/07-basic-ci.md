!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [CI pipeline](../operations/ci-pipeline.md).

# M7 — Basic CI (GitHub Actions)

## What it is

CI (continuous integration) runs the same `mvn test` you run locally, **on every push**, on a fresh machine. Nobody has to remember to run tests before merging.

This workflow is one job, `catalog-service`:

1. Check out the repo
2. Install Temurin JDK 25
3. Cache the Maven local repository
4. `./mvnw -B test` in `services/catalog-service`

`-B` is batch mode (no interactive prompts). GitHub’s `ubuntu-latest` already has Docker, so Testcontainers in `ProductPersistenceIT` can start Mongo.

The workflow file is `.github/workflows/ci.yml`. GitHub looks in that folder by convention.

It does **not** yet: format code, scan secrets, build images, or deploy. Those come later.

## Why we need it now

catalog-service is complete enough that a broken ArchUnit rule, a failing IT, or a bad POM should fail in the cloud, not only on your laptop. Without CI, “it works on my machine” is the only bar.

## Alternatives and trade-off

- **Jenkins / GitLab CI:** extra server or a different host. The code is already destined for GitHub.
- **Run tests only locally:** free, and it slips.
- **Path filters per service:** useful when there are 14 services. One service now, so the whole catalog job always runs.

GitHub Actions minutes are free for public repos; private repos have a monthly quota.

## Where it lives

`.github/workflows/ci.yml`

CI does not run until the repo has a **GitHub remote** and you **push**. This local folder is not a GitHub repository yet (`AndaruHP/java-ecommerce` does not exist). Creating the remote and pushing is a separate, explicit step (it publishes the code).

## Verify

You cannot click a green check on GitHub until the repo exists and `main` is pushed. What you can check now:

1. The file exists at `.github/workflows/ci.yml`.
2. Local tests still represent what CI will run:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\catalog-service
.\mvnw.cmd -B test
```

After a remote exists: GitHub → **Actions** → workflow **CI** → latest run should be green. `ProductPersistenceIT` must run (log contains `mongo:8`).

## Questions

1. Why run tests on a fresh VM instead of trusting `mvn test` on your laptop?
2. Why does this job need Docker, even though `application.yml` points at `localhost:27017`?
3. What should happen to this workflow when a second Maven module (inventory-service) appears?
