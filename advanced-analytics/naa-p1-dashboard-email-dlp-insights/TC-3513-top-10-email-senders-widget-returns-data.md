---
schema_version: 1
id: TC-3513
title: Top 10 Email Senders widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_top_10_email_senders
traceability:
  covers:
  - C48861900
  jira: []
---

## Objective

Top 10 Email Senders widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send app events from named senders. | Query returns at least 1 row with non-NULL user. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app_event.user and app_event.event_count with filter user != NULL, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row with non-NULL user.

## Notes

Migrated from TestRail C48861900. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
