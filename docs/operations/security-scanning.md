# Security scanning

Read first: [CI pipeline](ci-pipeline.md).

## The problem

A local teaching shop still has secrets in Compose files, realm JSON, and `application.yml`. A real secret can also be committed by accident. Dependencies can carry known vulnerabilities. Neither problem shows up in a unit test.

## The idea

A **secret scanner** looks through the repository for strings that look like credentials. A **vulnerability scanner** compares files and packages against known issues. A dependency bot can open update pull requests on a schedule.

## Role in this project

CI always runs Gitleaks and Trivy. OWASP dependency-check is an optional Maven profile. Dependabot opens weekly Maven and GitHub Actions updates.

## How it works here

1. **Gitleaks** runs in Docker against the working tree, with `--no-git`. It uses the repo config. Demo secrets in Compose, the Keycloak realm, Debezium config, `application.yml`, and the k6 config are allowlisted.
2. **Trivy** scans the filesystem for `CRITICAL` and `HIGH` findings and prints a table. The CI job sets `exit-code` to `0`, so a finding is reported and does not fail the build.
3. **OWASP dependency-check** lives in the Maven profile `owasp`. It can talk to the National Vulnerability Database (NVD). `failBuildOnCVSS` is `11`, so the scan reports without failing on a normal CVSS score.
4. **Dependabot** checks Maven and GitHub Actions every week, with at most 5 open pull requests. Major updates of `actions/checkout` and `actions/setup-java` are ignored.

Local demo passwords such as `alice` / `alice` are teaching credentials for this shop. They are not production secrets.

## Important code

The Gitleaks allowlist is path-based:

```toml
paths = [
  '''compose\.yaml$''',
  '''deploy[/\\]keycloak[/\\]''',
  '''application\.yml$''',
]
```

Those files are allowed to contain the local demo passwords. A secret in a Java source file is not on that list.

## Trade-offs

Trivy currently reports and does not fail CI. A High finding can land on `main` unless someone reads the job log.

Dependency-check is slow and optional. CI does not run it.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- .github/workflows/ci.yml
- .gitleaks.toml
- .github/dependabot.yml
- pom.xml
-->
