!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Observability](../concepts/observability.md).

# M22 — Metrics (Actuator, Prometheus, Grafana)

## What it is

Until now a failing service was “curl got no answer.” Metrics turn that into numbers you can graph.

Three layers:

1. **Actuator** (in each JVM) — HTTP endpoints on the app itself.
   - `/actuator/health` — overall: process + db + disk + …
   - `/actuator/health/liveness` — “is the JVM still a living process?” Kubernetes would **restart** on DOWN.
   - `/actuator/health/readiness` — “should this instance take traffic?” Kubernetes would **stop routing** on DOWN.
   - `/actuator/prometheus` — all meters in Prometheus text format.
2. **Prometheus** (Compose, port **9090**) — **pulls** those pages every 5s and stores time series. It does not live inside Kafka or inside Spring.
3. **Grafana** (Compose, port **3001**) — graphs the series. Dashboard **JVM and RED**.

**RED** is a request-focused trio, not extra code:

| Letter | Means | Series |
| --- | --- | --- |
| Rate | requests / second | `rate(http_server_requests_seconds_count[1m])` |
| Errors | 5xx / second | same series, `outcome="SERVER_ERROR"` |
| Duration | latency | `histogram_quantile` on `_bucket` |

**JVM** meters (heap, CPU, GC) come from Micrometer as soon as the Prometheus registry is on the classpath. No custom counters.

Spring Boot only exposes `health` over HTTP by default. We add `prometheus`. `env` / `beans` are not in `permitAll`, so an anonymous scrape gets **401**. Even with a JWT they would be **404** (not in `exposure.include`).

Probes are **health groups**. By default they do **not** include Postgres. A blip on the database must not restart every pod (`liveness`). `/actuator/health` still shows `db` because `show-components: always` (local learning).

Grafana is on **3001**, not 3000 — 3000 is reserved for the storefront CORS origin.

**Ceiling:** scrape is `permitAll` on the app port (LAN can read metrics). No separate management port, no scrape auth, no SLO alerts (M41), no traces (M23).

## Why we need it now

The next milestones add traces and logs. Those are useless if you cannot first answer “is inventory up, and is checkout slow?” Actuator is also what k8s probes will call later.

## Alternatives and trade-off

- **Push (OTel Collector, Datadog agent):** one more moving part. Prometheus pull matches how Spring exposes `/actuator/prometheus`.
- **Micrometer `/actuator/metrics` JSON:** good for one curl, bad for dashboards. Prometheus is the scrape contract.
- **JMX / VisualVM:** fine on your laptop, not a shared dashboard.
- **OpenTelemetry metrics already:** the plan’s backend is OTel later; this milestone is the Prometheus path you will still scrape locally.

## Where it lives

- Parent `pom.xml` — `spring-boot-starter-actuator` + `micrometer-registry-prometheus` (every module)
- Each `application.yml` — expose `health,prometheus`, enable probes, histogram for `http.server.requests`
- Security — `permitAll` on health + prometheus only (gateway already left `/actuator` outside its API matcher)
- `compose.yaml` — `prometheus` 9090, `grafana` 3001
- `deploy/observability/` — scrape config, Grafana datasource + dashboard

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd test
cd ..\gateway
.\mvnw.cmd test
```

With inventory running on 8081:

```powershell
curl.exe -s http://localhost:8081/actuator/health
curl.exe -s http://localhost:8081/actuator/health/liveness
curl.exe -s http://localhost:8081/actuator/prometheus | findstr jvm_memory
```

```powershell
docker compose up -d prometheus grafana
```

Open [http://localhost:9090/targets](http://localhost:9090/targets) (services you started should be UP) and [http://localhost:3001](http://localhost:3001) (anonymous viewer; admin/admin). Hit an API a few times so Rate is not a flat zero.

## Questions

1. Why is liveness *not* allowed to include “can I reach Postgres”?
2. Who calls `/actuator/prometheus` — Grafana, or Prometheus?
3. Why does `/actuator/beans` return 401 without a token, not 404?
