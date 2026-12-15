---
schema_version: 1
id: TC-3507
title: Emails Detected widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_emails_detected
traceability:
  covers:
  - C48861894
  jira: []
---

## Objective

Emails Detected widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send SMTP Proxy app events via event forwarder. | Query returns non-empty results and app_event.event_count > 0. |
| 2 | Wait 300s for pipeline ingestion. | — |
| 3 | Query Looker app_event explore for app_event.event_count (filters: event_timestamp_date=7 days, access_method=SMTP Proxy). | — |

## Expected Results

- Query returns non-empty results and app_event.event_count > 0.

## Notes

Migrated from TestRail C48861894. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
