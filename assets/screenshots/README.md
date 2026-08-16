# Screenshot Assets

Add only sanitized public portfolio images to this directory.

## Required filenames

```text
01-platform-architecture.png
02-grafana-application-observability.png
03-loki-tempo-correlation.png
04-cribl-routing.png
05-splunk-signal-separation.png
06-slo-error-budget.png
07-alert-to-servicenow.png
```

## Redaction requirements

Before committing an image, verify it does not expose:

- Passwords, API tokens, HEC tokens, distribution tokens, or cookies
- ServiceNow credentials, caller identity, or private incident content
- Personal browser tabs, bookmarks, email addresses, or account details
- Local usernames, filesystem paths, container IDs, or internal hostnames
- Customer, employer, or production data

Use synthetic telemetry and add a subtle ownership watermark.

## Current status

| File | Status |
|---|---|
| `01-platform-architecture.png` | Ready |
| `02-grafana-application-observability.png` | Ready |
| `03-loki-tempo-correlation.png` | Capture required |
| `04-cribl-routing.png` | Ready |
| `05-splunk-signal-separation.png` | Capture required |
| `06-slo-error-budget.png` | Ready |
| `07-alert-to-servicenow.png` | Ready |
