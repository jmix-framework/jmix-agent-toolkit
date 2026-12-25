---
name: jmix-configure-observability
description: Use when adding monitoring, metrics, tracing, Prometheus or OTLP export, Grafana dashboards, MDC log context, or custom observations to a Jmix 3 application.
---

# Configure Observability

Jmix records its operations as Micrometer observations. One observation produces a
timer (metric) and a span (trace). Everything is off by default.

## Steps

1. Add `implementation 'org.springframework.boot:spring-boot-starter-actuator'`: without
   it there is no `ObservationRegistry` bean, nothing is recorded, and code that injects
   the registry fails to start. Enable Jmix observations:
   ```properties
   # application.properties
   # DataManager load/save
   jmix.core.data-observation-enabled=true
   # views, fragments, data loaders, actions
   jmix.ui.ui-observation-enabled=true
   # Jmix 3 tag schema
   jmix.ui.legacy-monitoring-enabled=false
   ```
2. Add what the task asks for:
   - Metrics for Prometheus, the Jmix Grafana dashboards or exemplars: first read `references/prometheus.md` in this skill's folder.
   - Traces or OTLP export: first read `references/tracing.md` in this skill's folder.
   - Metrics or a span for a business operation: first read `references/custom-observation.md` in this skill's folder.
   - The user or custom keys in log lines: first read `references/mdc.md` in this skill's folder.
   - Settings for production: read **When the task asks for production settings** below.
   - If the project uses multitenancy and exports metrics, read **When the project uses multitenancy** below.
3. Verify. Open a view or call the changed code in the running application first:
   series and spans appear only after the operation runs. Then run the check of each
   special case you used, and the usual gates (`jmix-ide-static-analysis`,
   `jmix-verify-bootrun`).

Observation, span and tag names, and everything else not here: Jmix docs, Features →
Observability (https://docs.jmix.io/jmix/features/observability.html: Metrics, Tracing,
Logging pages).

## Forbidden

- `jmix.ui.legacy-monitoring-enabled=true`, which Studio sets when it upgrades a Jmix 2
  project: view and loader metrics keep the Jmix 2 tags (`view`, `lifeCycle`), fragment
  metrics are not recorded, and the Jmix 3 dashboards stay empty. Set it to `false` unless
  an existing Jmix 2 dashboard must keep working.
- Unique values (ids, usernames, order numbers) in `lowCardinalityKeyValue` or common
  tags: every value becomes a separate time series. They go to `highCardinalityKeyValue`
  (span only).
- `MDC.put` without removing the key: it leaks into the next request on the same thread.

## Special cases

### When the task asks for production settings

Follow "Configuration for Production" on the Metrics, Tracing and Logging pages of the
Jmix docs. In short: drop unused observations by prefix
(`management.observations.enable.spring.security=false`) and unused long task timers
(`management.metrics.observations.ignored-meters=long-task-timer`), enable percentile
histograms only per meter that needs them, and keep `eclipselink.logging.sql` and
`io.jmix` off `debug` (switch it on through the Actuator `loggers` endpoint).

### When the project uses multitenancy

`jmix.user.tenantId` is a tag of every `jmix.*` metric and multiplies the series by the
number of tenants. Unless a per-tenant breakdown is needed, drop it with a
`MeterFilter.ignoreTags("jmix.user.tenantId")` bean
(`io.micrometer.core.instrument.config.MeterFilter`; Spring Boot applies `MeterFilter`
beans to its registries).
