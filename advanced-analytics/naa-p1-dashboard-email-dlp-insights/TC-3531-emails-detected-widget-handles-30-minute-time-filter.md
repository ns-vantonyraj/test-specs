---
schema_version: 1
id: TC-3531
title: Emails Detected widget handles 30-minute time filter
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/email_dlp_dashboard/test_email_dlp_dashboard_smoke.py
    name: TestEmailDlpTimeRangeFilters::test_widget_emails_detected_30_minutes
traceability:
  covers:
  - C48861918
  jira: []
---

## Objective

Emails Detected widget handles 30-minute time filter

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events within the last 30 minutes. | Query returns results without error; count is logged (may be 0 due to pipeline latency). |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.event_count with event_timestamp_date=30 minutes. | — |

## Expected Results

- Query returns results without error; count is logged (may be 0 due to pipeline latency).

## Notes

Migrated from TestRail C48861918. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
