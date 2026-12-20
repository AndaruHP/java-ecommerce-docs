!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Security scanning](../operations/security-scanning.md).

# M44 — Security scanning (Gitleaks, Trivy, OWASP, Dependabot)

## What it is

M43 reads **source**. This milestone reads **secrets and dependencies**.

| Tool | Question | When |
| --- | --- | --- |
| **Gitleaks** | Did a password or token land in git? | CI job `security`, working tree (`--no-git`) |
| **Trivy fs** | Known CVEs in lockfiles and OS packages in the tree | Same job, **exit 0** (report, not a gate). Action pin is `v0.36.0` (`v` prefix — Aqua dropped unprefixed tags) |
| **OWASP dependency-check** | CVEs in the Maven graph vs NVD | Profile `owasp`, not default CI |
| **Dependabot** | Open a PR when a POM or Action tag moves | `.github/dependabot.yml`, weekly |

Local Compose, the Keycloak realm import, and `application.yml` hold **demo** passwords (`alice`/`bob`, `inventory`, `order-service-secret`). `.gitleaks.toml` allowlists those paths so the scanner still fails on a stray AWS key in a new file. `.env` stays gitignored.

Trivy’s first run is **report-not-gate** (`exit-code: 0`). A HIGH finding must not block learning until we have a baseline. Raise `exit-code` to `1` later.

OWASP talks to NVD. Without `NVD_API_KEY` it is slow and rate-limited. `failBuildOnCVSS` is **11** (CVSS tops out at 10), so the profile never fails the build until we pick a real ceiling. Not on the default `mvn test` path.

**Ceiling:** no container-image Trivy yet (images are M45), no secret rotation, no Snyk.

## Why we need it now

Fourteen services and a realm JSON. A leaked client secret in git is worse than an unformatted class. Dependabot is the boring loop that keeps Boot and Actions from rotting.

## Alternatives and trade-off

- **GitHub secret scanning only:** free on public repos, no local allowlist, no Maven CVE graph.
- **Fail CI on every Trivy HIGH today:** honest, and it will red-bar on a transitive we do not own yet.
- **OWASP on every push:** NVD without a key is a 10-minute flake.
- **git-secrets / detect-secrets:** fine; Gitleaks is one binary and one TOML.

## Where it lives

- `.gitleaks.toml`
- `.github/dependabot.yml`
- CI job `security`
- Parent POM profile `owasp`
- `SecurityScanningTest` in gateway

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd D:\Andaru\projects\java-ecommerce
cd services\gateway
.\mvnw.cmd -B -Dtest=SecurityScanningTest test
```

Optional (needs Docker): `docker run --rm -v ${PWD}:/path ghcr.io/gitleaks/gitleaks:v8.24.3 detect --no-git --source=/path --config=/path/.gitleaks.toml`

Optional (slow, NVD): `.\mvnw.cmd -B -Powasp -pl services/catalog-service -DskipTests org.owasp:dependency-check-maven:check`

## Questions

1. Why allowlist `application.yml` instead of deleting the demo passwords?
2. Why is Trivy `exit-code: 0` on the first run?
3. Why is OWASP a Maven profile, not a CI job next to Gitleaks?
