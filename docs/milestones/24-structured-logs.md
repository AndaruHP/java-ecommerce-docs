!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Observability](../concepts/observability.md).

# M24 — Structured logs (JSON + Loki)

## What it is

A log line is one event (“reserved stock”). A **trace** is the whole checkout. They join on **`traceId`**.

Until now the console was text. Grafana could not search “all lines for this checkout.” Now each line is **JSON** (ECS), and Micrometer already puts `traceId` / `spanId` in the MDC so they sit on the JSON object.

Shipping: JVM **OTLP logs** → collector `:4318` → Loki `:3100/otlp` → Grafana Explore (Loki). Same collector as traces (M23). Metrics stay on Prometheus (M22).

```
POST /orders  (trace abc)
  └─ log {"message":"…","traceId":"abc"}  → Loki
  └─ spans                                 → Tempo
```

In Grafana: Explore Tempo → a span → **Logs for this span**. Or Explore Loki `{service_name="order-service"}` — `traceId` is on the line and in OTLP metadata.

Boot sets up the OTLP log exporter. It does **not** hook Logback. The `OpenTelemetryAppender` + `OpenTelemetryAppender.install` is that hook. Without it, JSON is only on stdout.

**Ceiling:** console is JSON (harder to skim). Appender is still `-alpha`. Startup lines before the installer bean do not go to Loki. One ship path (OTLP), not Promtail as well — that would duplicate every line. No PII redaction.

## Why we need it now

M22 says *slow*. M23 says *which hop*. Logs say *what that hop printed*. The saga will emit many consumer lines; without `traceId` they are five greps.

## Alternatives and trade-off

- **Promtail / Alloy tailing files:** no alpha appender. Services run on the host, so Docker log scrape sees nothing; you would invent a log directory.
- **loki4j push from Logback:** skips the collector. Fine, but then logs and traces take different roads.
- **ELK:** heavier RAM than Loki for this laptop stack.

## Where it lives

- Parent `pom.xml` — `opentelemetry-logback-appender-1.0` (2.34.0-alpha, matches OTel API 1.68)
- Each service — `logging.structured.format.console: ecs`, OTLP logs endpoint, `logback-spring.xml`, installer bean
- `compose.yaml` — `loki` 3100
- Collector — logs pipeline to `http://loki:3100/otlp`

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\gateway
.\mvnw.cmd test
```

```powershell
docker compose up -d loki otel-collector grafana
curl.exe -s http://localhost:3100/ready
```

Start a service, hit an API, watch a JSON line with `"traceId"`. Open [http://localhost:3001](http://localhost:3001) → Explore → Loki → `{service_name="gateway"}` (or `order-service` after placing an order). From Tempo, Logs for this span should list the same id.

## Questions

1. Why is JSON on stdout not enough for Grafana to show inventory logs?
2. Who copies `traceId` into the log line — your code, or Micrometer MDC?
3. What would Loki store if you also ran Promtail against the same JSON stdout?
