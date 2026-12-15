---
schema_version: 1
id: TC-3514
title: Top 10 Email Recipients widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_top_10_email_recipients
traceability:
  covers:
  - C48861901
  jira: []
---

## Objective

Top 10 Email Recipients widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events with named recipients. | Query returns at least 1 row with non-NULL to_user. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.to_user and app_event.event_count with filter to_user != NULL, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row with non-NULL to_user.

## Notes

Migrated from TestRail C48861901. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
