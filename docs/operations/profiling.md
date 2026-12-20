# Profiling

Read first: [Load tests with k6](load-tests-k6.md), [Observability](../concepts/observability.md).

## The problem

Dashboards show that p95 rose. They do not show whether the JVM spent that time in JSON, in a database wait, or in lock contention. A flash-sale run can make inventory look slow for more than one reason.

## The idea

**Profiling** records where a running JVM spent time. A Java Flight Recording (JFR) is a timed capture of that process. JDK Mission Control opens the recording.

**Virtual threads** are lightweight Java threads. They help when many requests wait on I/O. They do not make a database pool unlimited.

## Role in this project

Inventory, order, and identity enable virtual threads. The gateway does not. Every Postgres service keeps Hikari `maximum-pool-size` at 10, with `minimum-idle` also 10. Payment, shipping, promotion, notification, and review use that same pool size.

## How it works here

1. Start the services the load script needs.
2. Start a k6 run, such as flash sale against inventory.
3. Find the process id of the JVM you care about.
4. Record for 60 seconds:

```powershell
jcmd <pid> JFR.start name=flash duration=60s filename=flash.jfr
```

5. Open `flash.jfr` in JDK Mission Control and look at the hot methods and the waiting threads.

The recording is useful only while the load is running. A quiet JVM mostly shows idle time.

## Important code

The pool stays small on purpose:

```yaml
hikari:
  maximum-pool-size: 10
  minimum-idle: 10
```

Virtual threads can wait for a connection. Raising the pool to hundreds just because virtual threads exist can overload Postgres.

## Trade-offs

This project does not ship a profiler UI of its own. JFR is a JDK tool.

Only three services enable virtual threads in config. Payment-service still starts a virtual thread for the 2 second `DELAY` task. A gateway profile will not look like an inventory profile.

Verified against ecommerce project commit `02b2009`.

<!--
Checked files:
- services/order-service/src/main/resources/application.yml
- services/inventory-service/src/main/resources/application.yml
- services/identity-service/src/main/resources/application.yml
- services/payment-service/src/main/resources/application.yml
- services/payment-service/src/main/java/com/andaru/ecommerce/payment/adapter/out/schedule/SleepLater.java
-->
