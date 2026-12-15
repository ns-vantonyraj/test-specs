---
schema_version: 1
id: TC-3526
title: Top 10 DLP Files Detected widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_top_10_dlp_files_detected
traceability:
  covers:
  - C48861913
  jira: []
---

## Objective

Top 10 DLP Files Detected widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events with dlp_file populated. | Query returns at least 1 row with non-NULL dlp_file. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for alert_event.event_count and alert_event.dlp_file with filter dlp_file != NULL, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row with non-NULL dlp_file.

## Notes

Migrated from TestRail C48861913. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
