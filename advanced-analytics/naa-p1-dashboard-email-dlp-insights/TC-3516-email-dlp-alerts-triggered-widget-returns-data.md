---
schema_version: 1
id: TC-3516
title: Email DLP Alerts Triggered widget returns data
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/email_dlp_dashboard/test_email_dlp_dashboard_smoke.py
    name: TestEmailDlpWidgetSmoke::test_widget_email_dlp_alerts_triggered
traceability:
  covers:
  - C48861903
  jira: []
---

## Objective

Email DLP Alerts Triggered widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send DLP alert events via event forwarder. | Query returns non-empty results and alert_event.event_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker alert_event explore for alert_event.event_count (filters: event_timestamp_date=7 days, alert_type=DLP, access_method=SMTP Proxy). | — |

## Expected Results

- Query returns non-empty results and alert_event.event_count > 0.

## Notes

Migrated from TestRail C48861903. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
