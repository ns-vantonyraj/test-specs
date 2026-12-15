---
schema_version: 1
id: TC-3522
title: Top 10 DLP Policies Triggered widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_top_10_dlp_policies_triggered
traceability:
  covers:
  - C48861909
  jira: []
---

## Objective

Top 10 DLP Policies Triggered widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events referencing named policies. | Query returns at least 1 row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.policy, list_of_action (dynamic list), alert_event.event_count, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row.

## Notes

Migrated from TestRail C48861909. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
