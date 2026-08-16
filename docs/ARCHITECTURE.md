# Architecture

## Design principles

1. **Collect once:** applications emit vendor-neutral OTLP telemetry.
2. **Separate concerns:** collection, processing, storage, visualization, and action remain independent.
3. **Correlate signals:** consistent service, environment, Kubernetes, trace, and span attributes connect telemetry.
4. **Route intentionally:** operational, analytics, security, and archival consumers receive only the data they require.
5. **Measure reliability:** SLIs, SLOs, error budgets, and burn rates turn telemetry into service objectives.
6. **Close the loop:** actionable alerts create correlated incidents and expose delivery health.

## Logical layers

```mermaid
flowchart TB
    L1["Experience Layer<br/>Spring Boot user journeys"]
    L2["Instrumentation Layer<br/>OpenTelemetry Java agent"]
    L3["Collection Layer<br/>Kubernetes agent + central collector"]
    L4["Processing Layer<br/>metadata, batching, governance, routing"]
    L5["Storage Layer<br/>Prometheus + Loki + Tempo + Splunk"]
    L6["Experience Layer<br/>Grafana dashboards and search"]
    L7["Action Layer<br/>Alertmanager + ServiceNow"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

## Component responsibilities

| Layer | Component | Responsibility |
|---|---|---|
| Application | Spring Boot workload | Produces HTTP activity, JVM telemetry, logs, and spans |
| Instrumentation | OpenTelemetry Java agent | Automatic application traces, metrics, and log correlation |
| Kubernetes collection | OpenTelemetry agent | Reads container logs, adds Kubernetes context, and scrapes metrics |
| Cluster state | kube-state-metrics | Exposes Kubernetes object and workload state |
| Central collection | OpenTelemetry Collector | Receives, batches, enriches, and exports OTLP signals |
| Stream governance | Cribl Stream | Classifies, transforms, redacts, routes, and monitors delivery |
| Metrics | Prometheus | Stores metrics and evaluates recording, alert, and SLO rules |
| Logs | Loki | Stores and queries structured application and Kubernetes logs |
| Traces | Tempo | Stores traces and exposes request waterfalls and span details |
| Visualization | Grafana | Correlates dashboards, logs, metrics, traces, and alerts |
| Analytics | Splunk Enterprise | Receives separated signals for search and operational analytics |
| Alerting | Alertmanager | Groups, deduplicates, inhibits, and routes alerts |
| Incident action | ServiceNow integration | Creates correlated incidents for critical alerts |

## Signal flow

```mermaid
flowchart LR
    APP["Application"] -->|"OTLP"| COL["OTEL Collector"]
    K8S["Kubernetes Agent"] -->|"OTLP"| COL

    COL -->|"metrics"| PROM["Prometheus"]
    COL -->|"logs"| LOKI["Loki"]
    COL -->|"traces"| TEMPO["Tempo"]
    COL -->|"all signals"| CRIBL["Cribl Stream"]

    CRIBL --> APPIDX["Application analytics"]
    CRIBL --> K8SIDX["Platform analytics"]
    CRIBL --> METIDX["Metrics analytics"]
    CRIBL --> TRACEIDX["Trace analytics"]

    PROM --> G["Grafana"]
    LOKI --> G
    TEMPO --> G
```

## Reliability and incident flow

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Pending: rule threshold exceeded
    Pending --> Firing: condition persists
    Firing --> Routed: Alertmanager groups and routes
    Routed --> IncidentCreated: critical severity
    IncidentCreated --> Investigating: correlated telemetry attached
    Investigating --> Resolved: service recovers
    Resolved --> [*]
```

## Public/private boundary

```mermaid
flowchart LR
    subgraph PUBLIC["Public showcase"]
        DOC["Architecture and narrative"]
        PIC["Sanitized screenshots"]
        ROI["Business value"]
        CV["Resume evidence"]
    end

    subgraph PRIVATE["Private implementation"]
        CODE["Source and integration code"]
        DEPLOY["Deployment manifests"]
        ROUTES["Routing pipelines"]
        RULES["Alert and SLO rules"]
        SECRETS["Local credentials"]
    end

    PRIVATE -. "produces sanitized evidence" .-> PUBLIC
```

## Production evolution

The demonstration topology is local. A production design should add high availability, horizontal scaling, persistent queues, TLS and workload identity, secrets management, tenancy and RBAC, immutable image versions, capacity testing, retention governance, disaster recovery, audit logging, and defined SLOs for the telemetry platform itself.

