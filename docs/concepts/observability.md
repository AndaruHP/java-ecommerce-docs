# Observability: metrics, tracing, and logs

Read first: [Microservices](microservices.md), [Saga orchestration](saga-orchestration.md).

## The problem

Checkout crosses the gateway, order-service, inventory, and payment. If Place order is slow, one log file is not enough. You need counts over time, a trace of that one request, and logs you can search by the same id.

## The idea

**Observability** means the system emits enough signals that you can ask what happened.

- **Metrics** are numbers over time, such as request count and latency.
- A **trace** follows one request across services. A **span** is one step in that trace.
- **Structured logs** are log lines as JSON fields, not only free text.

## Role in this project

Each service exposes `/actuator/prometheus`. Prometheus scrapes those ports every 5 seconds and keeps 6 hours of data. Services send traces and logs to the OpenTelemetry collector on port 4318. Tempo stores traces. Loki stores logs. Grafana on port 3001 shows all three.

Console logs use the ECS JSON format. Trace sampling is `1.0` locally, so every request is traced.

## How it works here

1. A request enters a service. Micrometer starts or continues a trace.
2. Outbound HTTP and the outbox `traceparent` carry that trace to the next hop.
3. The service records HTTP metrics, including a latency histogram.
4. Logs are written as JSON and also exported over OTLP.
5. Prometheus evaluates alert rules. Grafana is the UI. Alerts live in Prometheus, not in Grafana.

```mermaid
flowchart TD
  Services[Shop services] --> Prom[Prometheus]
  Services --> Otel[OTEL collector]
  Otel --> Tempo[Tempo]
  Otel --> Loki[Loki]
  Prom --> Grafana[Grafana]
  Tempo --> Grafana
  Loki --> Grafana
```

## Important code

The outbox stores `traceparent` so Debezium can put it on the Kafka header. The poller, when enabled, restores that parent before send:

```java
var span = TraceParents.follow(propagator, row.traceparent());
publish(row, span);
```

That is how a Kafka consume can stay on the same trace as the checkout that wrote the outbox row.

Prometheus scrapes the host JVMs through `host.docker.internal`. The shop services run on the host. The observability stack runs in Compose.

## Trade-offs

These tools make a multi-service shop debuggable. They also use RAM. Local Prometheus retention is 6 hours. Tempo keeps blocks for 1 hour. There is no Alertmanager. The three alert rules are documented on the operations page for dashboards and SLOs.

Verified against ecommerce project commit `98a8686`.

<!--
Checked files:
- services/order-service/src/main/resources/application.yml
- services/order-service/src/main/java/com/andaru/ecommerce/order/adapter/out/kafka/OutboxPoller.java
- compose.yaml
- deploy/observability/prometheus.yml
- deploy/observability/prometheus-alerts.yml
-->
