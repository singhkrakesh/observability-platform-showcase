# Signal Correlation

## Correlation model

The platform uses consistent OpenTelemetry resource attributes and request identifiers to connect signals:

| Attribute | Purpose |
|---|---|
| `service.name` | Identifies the application across all backends |
| `service.namespace` | Groups the service into its logical domain |
| `deployment.environment.name` | Separates lab, test, and production environments |
| Kubernetes namespace, pod, and container | Connects application behavior to workload health |
| `trace_id` | Connects logs to the complete distributed request |
| `span_id` | Connects a log to the precise operation within a trace |
| HTTP route and status | Connects RED metrics to trace and log searches |

## Debugging journey

```mermaid
flowchart TD
    A["Alert: error rate or latency burn"] --> B["Grafana service dashboard"]
    B --> C["Identify route and time window"]
    C --> D["Inspect Loki errors"]
    D --> E["Follow TraceID to Tempo"]
    E --> F["Locate slow or failed span"]
    F --> G["Check JVM and Kubernetes metrics"]
    G --> H["Validate broader impact in Splunk"]
    H --> I["Attach evidence to ServiceNow incident"]
```

## Example investigation narrative

1. The latency SLI drops and the error budget begins burning.
2. The application dashboard identifies the affected HTTP route.
3. Loki shows an exception during the same time range.
4. The log's TraceID opens the request waterfall in Tempo.
5. A slow database or application span identifies the likely failure point.
6. JVM and pod metrics show whether memory, CPU, restart, or readiness pressure contributed.
7. Splunk confirms whether the symptom is isolated or appears across platform telemetry.
8. The critical alert is correlated with a ServiceNow incident for operational ownership.

The public gallery should demonstrate this journey with synthetic identifiers and redacted infrastructure details.

