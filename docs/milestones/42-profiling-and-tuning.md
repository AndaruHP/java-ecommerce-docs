!!! note
    Original milestone note, written tersely during the build. For a slower explanation, read [Profiling](../operations/profiling.md).

# M42 — Profiling and tuning (JFR, virtual threads, Hikari)

## What it is

k6 and the SLO dashboard tell you **that** p99 moved. JFR tells you **why**. This milestone pins three knobs and writes the model down — it does not invent a 10-minute shootout.

### 1. Virtual threads (inventory, order, identity)

Those services are **blocking**: JPA, RestClient, Hikari. Java 25 can run each request on a virtual thread:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Tomcat no longer needs a 200-wide platform-thread pool to hold 200 checkouts that are waiting on Postgres. The gateway stays **WebFlux / Netty**. VT does not replace the event loop; Redis rate limiting there is already reactive.

### 2. HikariCP is still the real ceiling

```yaml
spring:
  datasource:
    hikari:
      pool-name: inventory   # or orders / identity
      maximum-pool-size: 10
      minimum-idle: 10
```

10 connections, warmed so the flash sale does not pay a first-request ramp. **Do not** set this to 200 because VT is cheap. Extra virtual threads would queue on the pool; Postgres would get a thundering herd.

### 3. JFR (on the host JVM, 60s around k6)

```powershell
# pid from jps / Task Manager after spring-boot:run
jcmd <pid> JFR.start name=flash settings=profile duration=60s filename=$env:TEMP\flash.jfr
k6 run load\k6\flash-sale.js
# wait for the 60s dump, then
jfr print --events jdk.JavaMonitorWait,jdk.ThreadPark,jdk.SocketRead $env:TEMP\flash.jfr
```

Or start the JVM with `-XX:StartFlightRecording=filename=inventory.jfr,dumponexit=true`.

Look at: `jdk.JavaMonitorWait` (Hikari), `jdk.ThreadPark` (VT waiting), `jdk.SocketRead` (RestClient/Postgres), GC. A 409 from optimistic locking is **business**, not a thread stall — the SQL `UPDATE ... WHERE version=?` returning 0 rows.

**Ceiling:** no async profiler flame graph in CI, no G1 vs ZGC bake-off, no changing `-Xmx`. Gateway is not on VT.

## Why we need it now

M40/M41 produce load and numbers. Without a story for threads vs the pool, the next “fix” is usually “raise Hikari to 100,” which hurts.

## Alternatives and trade-off

- **Platform threads only:** simpler mental model, Tomcat 200 caps waiters. Fine until checkout waits on payment DELAY.
- **WebFlux on inventory:** rewrites JPA. Not this shop.
- **Bigger Hikari than Postgres `max_connections`:** the database falls over first.
- **YourKit / VisualVM sampling:** fine locally; JFR is in the JDK.

## Where it lives

- inventory / order / identity `application.yml` — VT + Hikari 10
- `ThreadAndPoolTuningTest` on inventory and order
- This note

## Verify

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-25.0.5.10002-hotspot"
cd services\inventory-service
.\mvnw.cmd -Dtest=ThreadAndPoolTuningTest,StockItemTest,StockOptimisticLockIT test
cd ..\order-service
.\mvnw.cmd -Dtest=ThreadAndPoolTuningTest,OrderServiceTest test
```

Optional: run inventory, `jcmd`, then `k6 run load\k6\flash-sale.js`, open the `.jfr` in JDK Mission Control.

## Questions

1. Why enable virtual threads on inventory but **not** on the gateway?
2. Why keep Hikari at 10 after enabling VT?
3. Why is a pile of HTTP 409 in the flash sale not a JFR “blocked threads” incident?
