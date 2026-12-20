# Static analysis

Read first: [CI pipeline](ci-pipeline.md).

## The problem

Unit tests catch behaviour the tests already know about. They do not catch a formatting drift, a likely null bug, or a compile-time pattern that a reviewer would miss. If every service used a different checker, CI would become a pile of one-off scripts.

## The idea

**Static analysis** reads source code without starting the shop. A formatter checks layout. A bug finder looks for known defect patterns. A hosted scanner can keep a longer quality history.

## Role in this project

The parent Maven file owns the plugin versions. CI runs only a slice of those tools, on two modules. The rest stay available as local Maven commands or optional profiles.

## How it works here

1. **Spotless** uses Palantir Java Format. It includes `src/main/java` and `src/test/java`. CI runs `spotless:check` on the gateway. A drift fails the quality job. `spotless:apply` rewrites the files to the project format.
2. **SpotBugs** runs with effort `Max` and threshold `High`. CI runs `spotbugs:check` on catalog-service, with tests skipped. A High finding fails the job.
3. **Error Prone** is the optional Maven profile `errorprone`. It plugs into the compiler. CI does not enable that profile.
4. **SonarCloud** runs in the quality job only when `SONAR_TOKEN` is not empty. The scan skips tests and uses the Maven Sonar plugin.

These tools never call the gateway or Keycloak. A failed quality job is a code check.

## Important code

SpotBugs is configured once, then reused:

```xml
<effort>Max</effort>
<threshold>High</threshold>
<failOnError>true</failOnError>
```

`High` means only the more serious findings fail the build. Lower findings can still exist in the report.

## Trade-offs

CI formats one module and bug-scans one module. That keeps the quality job short. It also means a formatting drift in order-service is not caught by the current CI quality job.

SonarCloud is optional. A missing token skips that step instead of failing the pipeline.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- .github/workflows/ci.yml
- pom.xml
-->
