---
schema_version: 1
id: TC-3510
title: Emails With Email DLP Alerts widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_emails_with_dlp_alerts
traceability:
  covers:
  - C48861897
  jira: []
---

## Objective

Emails With Email DLP Alerts widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events including some with alert_type=DLP. | Query returns non-empty results and app_event.event_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.event_count with additional filter alert_type=DLP. | — |

## Expected Results

- Query returns non-empty results and app_event.event_count > 0.

## Notes

Migrated from TestRail C48861897. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
