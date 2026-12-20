# Dashboards and SLO alerts

Read first: [Observability](../concepts/observability.md).

## The problem

A single slow checkout is a trace. A shop that is slowly getting worse is a pattern: error ratio, p95 latency, Kafka lag. Those patterns need stored metrics and rules that fire when a target is missed.

## The idea

A **service level objective (SLO)** is a numeric target, such as "p95 stays under 300 ms". Prometheus stores the metrics and evaluates alert rules. Grafana draws the dashboards. An alert is a rule result, not a page in Grafana.

## Role in this project

Prometheus listens on port 9090. Grafana listens on port 3001. Local Prometheus keeps 6 hours of data. The shop JVMs run on the host, so Prometheus scrapes `host.docker.internal` on each service port.

## How it works here

1. Each service exposes `/actuator/prometheus`.
2. Prometheus scrapes those ports every 5 seconds.
3. Grafana loads two dashboards: JVM and RED, and the SLO dashboard.
4. The SLO dashboard shows throughput, 5xx error ratio, availability, p95, p99, and Kafka consumer lag.
5. Prometheus loads three alert rules. There is no Alertmanager in this local stack, so a firing alert is visible on Prometheus and is not sent onward.

The three rules:

- **HighErrorRate**: 5xx ratio above 5% for 2 minutes
- **SlowP95**: p95 latency above 300 ms for 5 minutes
- **KafkaConsumerLag**: lag above 1000 for 5 minutes

The learning targets behind those rules are availability at least 95% over 5 minutes, and p95 under 300 ms.

```mermaid
flowchart LR
  JVMs[Shop JVMs] --> Prom[Prometheus :9090]
  Prom --> Grafana[Grafana :3001]
  Prom --> Alerts[Alert rules]
```

## Important code

The error-rate rule is a ratio, not a raw count:

```yaml
sum(rate(http_server_requests_seconds_count{outcome="SERVER_ERROR"}[5m]))
/
clamp_min(sum(rate(http_server_requests_seconds_count[5m])), 0.001)
> 0.05
```

`clamp_min` keeps the divide from exploding when traffic is near zero.

## Trade-offs

These alerts need the shop JVMs running on the host. If a service is down, Prometheus simply fails that scrape.

There is no Alertmanager, no paging, and no production on-call path. The local stack teaches the metrics and the rules.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- deploy/observability/prometheus-alerts.yml
- deploy/observability/prometheus.yml
- deploy/observability/grafana/provisioning/dashboards/json/slo.json
- compose.yaml
-->
