!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Static analysis](../operations/static-analysis.md).

# M43 — Static analysis (Spotless, SpotBugs, Error Prone, SonarCloud)

## What it is

CI already runs **tests**. Tests do not catch “this class is formatted like three people” or “this method always NPEs.” Static analysis reads the source without executing it.

| Tool | Question | When |
| --- | --- | --- |
| **Spotless** (Palantir Java Format) | Does this file match the house style? | `spotless:check` on **gateway** in CI |
| **SpotBugs** | High-confidence bug patterns in bytecode | `spotbugs:check` on **catalog-service** |
| **Error Prone** | javac plugin, extra compile-time checks | Maven profile `errorprone` (not default) |
| **SonarCloud** | coverage + smells on the whole repo | CI job only if `SONAR_TOKEN` is set |

Spotless is **not** run on every module yet. Palantir would rewrite hundreds of files in one commit. Gateway is the sample; other services join later with `./mvnw spotless:apply`. SpotBugs `threshold` is **High** so we do not fail the build on noisy Low findings.

Error Prone needs extra `--add-exports` on JDK 16+ and is easy to break on a new JDK. It lives in `-Perrorprone` so `mvn test` stays the same.

SonarCloud needs an org + token (GitHub secret `SONAR_TOKEN`). Without it the quality job still runs Spotless + SpotBugs and **skips** Sonar. `sonar-project.properties` is the project key.

**Ceiling:** no Spotless ratchet on the whole tree, no Error Prone on every compile, no quality gate “coverage 80%.”

## Why we need it now

Fourteen services. Style and “this NPE is obvious” should fail in CI, not in a PR review comment. Security scanners (M44) are a different class of finding.

## Alternatives and trade-off

- **Checkstyle / PMD only:** overlap with SpotBugs + Error Prone; more XML.
- **Format everything today:** honest, a 1k-file diff that hides the plugin. Sample module first.
- **Sonar as the only tool:** needs a cloud account before any local `mvn` works.

## Where it lives

- Parent `pom.xml` — Spotless plugin, SpotBugs pluginManagement, profile `errorprone`
- `sonar-project.properties`
- CI job `quality`
- `QualityPluginsTest` in gateway

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd D:\Andaru\projects\java-ecommerce
.\mvnw.cmd -B -pl services/gateway spotless:apply
.\mvnw.cmd -B -pl services/gateway spotless:check
.\mvnw.cmd -B -pl services/catalog-service -DskipTests spotbugs:check
cd services\gateway
.\mvnw.cmd -Dtest=QualityPluginsTest test
```

Optional: `.\mvnw.cmd -B -pl services/catalog-service -Perrorprone -DskipTests compile`

Sonar: create the project on [sonarcloud.io](https://sonarcloud.io), add `SONAR_TOKEN` to GitHub Actions secrets.

## Questions

1. Why format only gateway in CI instead of every module?
2. Why is Error Prone a profile, not the default compiler?
3. Why can the quality job be green when Sonar did not run?
