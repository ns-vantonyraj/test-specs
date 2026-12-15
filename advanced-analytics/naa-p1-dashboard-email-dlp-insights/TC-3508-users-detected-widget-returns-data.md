---
schema_version: 1
id: TC-3508
title: Users Detected widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_users_detected
traceability:
  covers:
  - C48861895
  jira: []
---

## Objective

Users Detected widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events from multiple distinct senders. | Query returns non-empty results and app_event.distinct_user_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.distinct_user_count with default filters. | — |

## Expected Results

- Query returns non-empty results and app_event.distinct_user_count > 0.

## Notes

Migrated from TestRail C48861895. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
