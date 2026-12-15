---
schema_version: 1
id: TC-3532
title: Widget count guard validates 22 widget tests exist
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
    name: test_widget_count_matches_dashboard
traceability:
  covers:
  - C48861919
  jira: []
---

## Objective

Widget count guard validates 22 widget tests exist

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Inspect TestEmailDlpWidgetSmoke class. | Exactly 22 test_widget_ methods found; test fails if count drifts from dashboard widget count. |
| 2 | Count all methods starting with test_widget_. | — |

## Expected Results

- Exactly 22 test_widget_ methods found; test fails if count drifts from dashboard widget count.

## Notes

Migrated from TestRail C48861919. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
