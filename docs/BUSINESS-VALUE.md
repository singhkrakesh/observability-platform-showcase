# Business Value and ROI

## Executive value

The platform demonstrates how open instrumentation and controlled routing can reduce operational effort, accelerate incident response, and limit unnecessary premium-platform ingestion. Destinations can evolve without reinstrumenting applications.

## Value levers

| Value lever | Demonstrated capability | KPI |
|---|---|---|
| Faster detection | Synthetic checks, SLO alerts, and unified dashboards | Mean time to detect |
| Faster diagnosis | Correlated metrics, logs, traces, and Kubernetes context | Mean time to identify |
| Faster recovery | Automated alert-to-incident workflow | Mean time to restore |
| Lower ingest cost | Filtering, sampling, redaction, and selective routing | GB/day and cost/GB |
| Lower lock-in | OpenTelemetry collection and fan-out | Migration effort avoided |
| Reliability governance | SLOs, burn rates, and error budgets | SLO attainment |

## Customer-validated calculation model

```text
Annual incident value
  = incidents/year × hours saved/incident × engineering cost/hour

Annual ingest savings
  = GB reduced/day × destination cost/GB × 365

Annual migration value
  = teams avoiding reinstrumentation × migration hours/team × cost/hour

Net annual value
  = incident value + ingest savings + migration value
  - annual platform and operating cost

ROI % = net annual value / annual platform and operating cost × 100
```

This showcase does not claim measured savings. Production ROI should use customer-approved baselines and observed pilot results.

## Pilot evidence to collect

- Telemetry received, reduced, and delivered by destination
- Alert-to-incident delivery success rate
- MTTD, MTTA, MTTI, and MTTR
- Incidents supported by correlated telemetry
- SLO attainment and error-budget consumption
- Destination outages absorbed without data loss
- Engineering time avoided through common OTLP instrumentation

