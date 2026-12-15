---
schema_version: 1
id: TC-3509
title: Objects Detected widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_objects_detected
traceability:
  covers:
  - C48861896
  jira: []
---

## Objective

Objects Detected widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events with unique object names. | Query returns non-empty results and app_event.distinct_object_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.distinct_object_count with default filters. | — |

## Expected Results

- Query returns non-empty results and app_event.distinct_object_count > 0.

## Notes

Migrated from TestRail C48861896. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
