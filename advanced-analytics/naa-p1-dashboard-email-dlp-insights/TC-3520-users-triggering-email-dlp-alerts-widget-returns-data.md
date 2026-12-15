---
schema_version: 1
id: TC-3520
title: Users Triggering Email DLP Alerts widget returns data
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/email_dlp_dashboard/test_email_dlp_dashboard_smoke.py
    name: TestEmailDlpWidgetSmoke::test_widget_users_triggering_dlp_alerts
traceability:
  covers:
  - C48861907
  jira: []
---

## Objective

Users Triggering Email DLP Alerts widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events from multiple users. | Query returns non-empty results and alert_event.distinct_user_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.distinct_user_count. | — |

## Expected Results

- Query returns non-empty results and alert_event.distinct_user_count > 0.

## Notes

Migrated from TestRail C48861907. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
