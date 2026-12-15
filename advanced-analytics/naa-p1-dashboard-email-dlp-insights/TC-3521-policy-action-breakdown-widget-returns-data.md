---
schema_version: 1
id: TC-3521
title: Policy Action Breakdown widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_policy_action_breakdown
traceability:
  covers:
  - C48861908
  jira: []
---

## Objective

Policy Action Breakdown widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events with different action values. | Query returns at least 1 action-bucketed row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.event_count and alert_event.action sorted desc. | — |

## Expected Results

- Query returns at least 1 action-bucketed row.

## Notes

Migrated from TestRail C48861908. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
