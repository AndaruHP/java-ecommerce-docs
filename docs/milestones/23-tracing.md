!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Observability](../concepts/observability.md).

# M23 — Distributed tracing (OpenTelemetry + Tempo)

## What it is

A **trace** is one checkout’s journey. Each step is a **span** (HTTP in gateway, reserve in inventory, outbox poller, Kafka consume). They join because every hop carries the same **trace ID**.

W3C header (HTTP and Kafka):

```
traceparent: 00-{trace-id}-{parent-span-id}-{flags}
```

HTTP is automatic if you inject `RestClient.Builder` (order already does). Kafka needs `observation-enabled: true` or the consumer starts a **new** trace.

The outbox poller runs **later, on another thread**. The HTTP span is already finished. So we store `traceparent` on the outbox **row**, and the poller restores it before `KafkaTemplate.send`. Without that column, Tempo would show two unrelated trees: “POST /orders” and “inventory listener”.

```
POST /orders  (gateway → order)
    ├─ HTTP reserve  (order → inventory)
    ├─ DB outbox.traceparent = 00-abc-…
    └─ (seconds later) poller restores abc → Kafka header
            └─ inventory @KafkaListener  (same abc)
```

Export path: JVM **OTLP HTTP** → Collector `:4318` → Tempo → Grafana Explore (Tempo). Metrics stay on Prometheus (M22). Logs with `traceId` are M24.

Find the trace in Grafana Explore → Tempo (search service `order-service`). The HTTP hop and the Kafka hop share one trace id because the outbox row stored `traceparent`.

**Ceiling:** no JDBC spans. Sampling **1.0** (local). Poller still sends inside the row lock. Collector is a hop, not a vendor.

## Why we need it now

M22 says *checkout is slow*. A trace says *which hop*. The saga (next stage) is several Kafka steps; without this they look like separate incidents.

## Alternatives and trade-off

- **Java agent:** zero code, version-fragile, fights other agents.
- **Send OTLP straight to Tempo:** fewer containers. The plan named a Collector so the backend can change later.
- **Skip the outbox column:** HTTP+Kafka auto-instrumentation is not enough; the poller is a time gap, not a thread hop.

## Where it lives

- Parent POM — `spring-boot-starter-opentelemetry`
- `outbox.traceparent` — Flyway V3; captured in `OutboxOrderEventPublisher`, restored in `OutboxPoller`
- `spring.kafka.template|listener.observation-enabled` — order producer, inventory consumer (+ DLT)
- `compose.yaml` — `otel-collector` 4318, `tempo` 3200

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\order-service
.\mvnw.cmd test
cd ..\gateway
.\mvnw.cmd test
```

```powershell
docker compose up -d otel-collector tempo grafana
```

Place an order (gateway or order-service). Open [http://localhost:3001](http://localhost:3001) → Explore → Tempo → Search `order-service`. You should see HTTP reserve and, after the poller, the Kafka consume on the **same** trace id.

## Questions

1. Why can’t the poller just “use the current ThreadLocal span” from POST /orders?
2. Who writes `traceparent` onto the Kafka record — your poller, or `KafkaTemplate` after the context is restored?
3. What would Tempo show if inventory’s `listener.observation-enabled` stayed `false`?
