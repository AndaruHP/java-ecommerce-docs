!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Dashboards and SLO alerts](../operations/dashboards-and-slo-alerts.md).

# M41 — System dashboards and SLO alerts

## What it is

M22 graphs Rate / Errors / Duration p95 / JVM. That is a **health wall**, not a promise. An SLO is a number you are willing to page on.

| SLO (local learning) | Signal | Alert |
| --- | --- | --- |
| Availability ≥ 95% over 5m | 5xx / all HTTP | `HighErrorRate` if 5xx ratio > 5% for 2m |
| p95 < 300ms | histogram quantile | `SlowP95` for 5m |
| Consumers keep up | Kafka lag | `KafkaConsumerLag` if lag > 1000 for 5m |

Grafana dashboard **SLO latency throughput errors lag** (`marketplace-slo`): throughput, error ratio, availability, **p95 and p99**, Kafka lag.

Alerts live in Prometheus (`rule_files`), not in Grafana. Firing shows on [http://localhost:9090/alerts](http://localhost:9090/alerts). No Alertmanager / Slack — ceiling.

Lag series come from the Kafka client Micrometer binders on inventory/order/search/… If a service is not running, the panel is empty; the alert stays silent.

**Ceiling:** 95% / 300ms are **laptop** budgets so you can see a firing alert during k6, not production e-commerce SLOs. No multi-window burn-rate (Google SRE). No recording rules.

## Why we need it now

k6 (M40) produces traffic. Without SLOs you only have pretty lines. The next milestone profiles *why* p99 moved; you need the number first.

## Alternatives and trade-off

- **Grafana-only alerts:** need Grafana running to page. Prometheus rules work with `promtool` and GitOps later.
- **kafka_exporter:** extra container. Client metrics are already on `/actuator/prometheus` when the consumer is up.
- **p95 only:** hides tail. Flash sale pain is p99.

## Where it lives

- `deploy/observability/prometheus-alerts.yml`
- `deploy/observability/prometheus.yml` — `rule_files`
- `deploy/observability/grafana/.../slo.json`
- `compose.yaml` — mount alerts.yml
- `SloObservabilityTest` in gateway

## Verify

```powershell
cd services\gateway
.\mvnw.cmd test
docker compose up -d prometheus grafana
```

Open [http://localhost:3001](http://localhost:3001) → **SLO latency throughput errors lag**. [http://localhost:9090/alerts](http://localhost:9090/alerts) should list the three rules (Inactive until you burn them). Run `k6 run load\k6\browse.js` and watch throughput.

## Questions

1. Who evaluates `HighErrorRate` — Grafana, or Prometheus?
2. Why is a missing Kafka lag series **not** an alert?
3. Why p99 as well as p95?
