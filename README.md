# Observability Platform Showcase

[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-logs%20%7C%20metrics%20%7C%20traces-425CC7)](https://opentelemetry.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Prometheus%20%7C%20Loki%20%7C%20Tempo-F46800)](https://grafana.com/)
[![Cribl](https://img.shields.io/badge/Cribl-Stream-00E6A8)](https://cribl.io/)
[![Splunk](https://img.shields.io/badge/Splunk-Enterprise-65A637)](https://www.splunk.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5)](https://kubernetes.io/)

> A public portfolio showcase by **Rakesh Singh**. The deployable implementation, manifests, routing pipelines, credentials, and integration source are maintained in a private repository.

This project demonstrates an end-to-end, vendor-neutral observability platform for a Spring Boot application running on Kubernetes. OpenTelemetry collects application and platform signals; Grafana correlates them; Cribl governs and routes them; Splunk provides an analytics destination; and critical alerts create ServiceNow incidents.

## Outcomes demonstrated

- Unified collection of logs, metrics, and traces through OpenTelemetry
- Kubernetes workload and cluster-state visibility
- RED, JVM, infrastructure, SLO, and error-budget dashboards
- Logs-to-traces, traces-to-logs, and traces-to-metrics correlation
- Cribl signal classification, normalization, routing, and fan-out
- Dedicated Splunk indexes for application and platform telemetry
- Blackbox monitoring and actionable Prometheus alerting
- Alertmanager-to-ServiceNow incident automation
- Observability of the observability platform itself

## Platform architecture

```mermaid
flowchart LR
    subgraph K8S["Kubernetes / Minikube"]
        APP["Spring Boot Application<br/>OpenTelemetry Java Agent"]
        AGENT["OpenTelemetry Agent<br/>Logs + Kubernetes Metrics"]
        KSM["kube-state-metrics"]
        KSM --> AGENT
    end

    subgraph CORE["Telemetry and Operations Platform"]
        OTEL["OpenTelemetry Collector"]
        PROM["Prometheus"]
        LOKI["Loki"]
        TEMPO["Tempo"]
        GRAFANA["Grafana"]
        CRIBL["Cribl Stream"]
        SPLUNK["Splunk Enterprise"]
        ALERT["Alertmanager"]
        BRIDGE["Incident Integration"]
    end

    APP -->|"OTLP logs, metrics, traces"| OTEL
    AGENT -->|"OTLP logs and metrics"| OTEL
    OTEL -->|"metrics"| PROM
    OTEL -->|"logs"| LOKI
    OTEL -->|"traces"| TEMPO
    OTEL -->|"OTLP"| CRIBL
    CRIBL -->|"governed telemetry"| SPLUNK
    PROM --> GRAFANA
    LOKI --> GRAFANA
    TEMPO --> GRAFANA
    PROM --> ALERT
    ALERT --> BRIDGE
    BRIDGE --> SN["ServiceNow Incident"]
```

## Signal destinations

| Signal | Operational view | Governed route | Analytics destination |
|---|---|---|---|
| Application logs | Grafana + Loki | Cribl application route | Splunk application index |
| Kubernetes logs | Grafana + Loki | Cribl platform route | Splunk Kubernetes index |
| Metrics | Grafana + Prometheus | Cribl metrics route | Splunk metrics index |
| Traces and spans | Grafana + Tempo | Cribl trace route | Splunk trace index |

Exact route expressions, credentials, index definitions, and deployment files are intentionally excluded from this public repository.

## Troubleshooting workflow

```mermaid
sequenceDiagram
    actor Engineer
    participant G as Grafana
    participant P as Prometheus
    participant L as Loki
    participant T as Tempo
    participant C as Cribl
    participant S as Splunk

    P-->>G: Latency or error-rate anomaly
    Engineer->>G: Select affected service and time range
    G->>L: Open correlated application logs
    L-->>Engineer: Log with trace and span identifiers
    Engineer->>T: Follow TraceID
    T-->>Engineer: Request waterfall and slow span
    Engineer->>G: Return to related metrics
    C-->>S: Route governed copy for analytics
    Engineer->>S: Validate platform-wide impact
```

## Evidence gallery

The public evidence set is organized in [Demo Gallery](docs/DEMO-GALLERY.md). It covers:

1. Application and Kubernetes overview
2. Grafana correlated observability dashboard
3. Loki log-to-Tempo trace navigation
4. Cribl OTLP routing and destination health
5. Splunk signal separation
6. SLO and error-budget monitoring
7. Prometheus alert to ServiceNow incident lifecycle

Screenshots will use synthetic data and redact credentials, session identifiers, host-specific paths, incident callers, and account details.

## Business value

| Value lever | Demonstrated result | KPI |
|---|---|---|
| Faster detection | Synthetic checks, RED metrics, and SLO alerts | MTTD |
| Faster diagnosis | Correlated metrics, logs, traces, and Kubernetes context | MTTI |
| Faster recovery | Automated incident creation and enrichment | MTTR |
| Telemetry economics | Filtering, routing, sampling, and destination choice | GB/day and cost/GB |
| Lower lock-in | OTLP collection independent of the backend | Migration effort avoided |
| Reliability governance | SLOs and error-budget visibility | SLO attainment |

See [Business Value and ROI](docs/BUSINESS-VALUE.md).

## Resume summary

> Designed and implemented an end-to-end OpenTelemetry observability platform integrating Kubernetes, Grafana, Prometheus, Loki, Tempo, Cribl Stream, Splunk, Alertmanager, and ServiceNow. Delivered correlated troubleshooting, signal-aware routing, SLO/error-budget monitoring, and automated incident creation.

More resume-ready material is available in [Resume Profile](docs/RESUME-PROFILE.md).

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Signal Correlation](docs/SIGNAL-CORRELATION.md)
- [Demo Gallery](docs/DEMO-GALLERY.md)
- [Business Value and ROI](docs/BUSINESS-VALUE.md)
- [Resume Profile](docs/RESUME-PROFILE.md)
- [Screenshot Guide](assets/screenshots/README.md)

## Scope and security

This repository contains presentation material only. It intentionally excludes:

- Application and integration source code
- Docker Compose and Kubernetes manifests
- OpenTelemetry Collector configuration
- Cribl sources, pipelines, routes, and destinations
- Splunk index and receiver configuration
- Alert rules and ServiceNow integration implementation
- Credentials, tokens, cookies, internal URLs, and environment files

See [NOTICE.md](NOTICE.md) for portfolio-use terms.

## Suggested GitHub topics

`opentelemetry` · `observability` · `grafana` · `prometheus` · `loki` · `tempo` · `cribl` · `splunk` · `kubernetes` · `sre` · `slo` · `servicenow` · `portfolio`

