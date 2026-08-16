# Demo Gallery

This gallery is intentionally separated from the private implementation. Add sanitized screenshots to `assets/screenshots/` using the filenames below.

## 1. Platform architecture

![Platform architecture](../assets/screenshots/01-platform-architecture.png)

**Demonstrates:** vendor-neutral collection, multiple operational backends, governed routing, analytics, alerting, and incident automation.

## 2. Grafana application observability

![Grafana application dashboard](../assets/screenshots/02-grafana-application-observability.png)

**Demonstrates:** availability, throughput, errors, latency, JVM behavior, pod health, logs, and recent traces in one application view.

## 3. Log-to-trace correlation

**Planned image:** `assets/screenshots/03-loki-tempo-correlation.png`

**Demonstrates:** selecting a log with a TraceID and opening the exact request waterfall and span details.

## 4. Cribl telemetry routing

![Cribl routing](../assets/screenshots/04-cribl-routing.png)

**Demonstrates:** classifying OTLP signals and routing application logs, Kubernetes logs, metrics, and traces independently.

## 5. Splunk signal separation

**Planned image:** `assets/screenshots/05-splunk-signal-separation.png`

**Demonstrates:** application, platform, metric, and trace telemetry arriving in separate analytics indexes.

## 6. SLO and error budget

![SLO dashboard](../assets/screenshots/06-slo-error-budget.png)

**Demonstrates:** availability and latency objectives, SLI performance, burn rate, and remaining error budget.

## 7. Alert-to-incident automation

![Alertmanager and ServiceNow](../assets/screenshots/07-alert-to-servicenow.png)

**Demonstrates:** a critical Prometheus alert routed by Alertmanager and represented as a correlated ServiceNow incident.

## Capture checklist

- Use a recent but narrow time window with visible activity.
- Use synthetic traffic and test incidents only.
- Hide browser bookmarks, personal tabs, usernames, and local filesystem paths.
- Redact tokens, passwords, cookies, endpoint secrets, and session identifiers.
- Crop each image to the relevant product view.
- Add a subtle `Rakesh Singh — Observability Platform Showcase` watermark.
- Prefer 1600×900 PNG images for consistent presentation.
