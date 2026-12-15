---
schema_version: 1
id: TC-3528
title: Email DLP Alert Details grid returns data
product: Advanced Analytics
feature: NAA P1 Dashboard Email DLP Insights
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/email_dlp_dashboard/test_email_dlp_dashboard_smoke.py
    name: TestEmailDlpWidgetSmoke::test_widget_email_dlp_alert_details
traceability:
  covers:
  - C48861915
  jira: []
---

## Objective

Email DLP Alert Details grid returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events with all detail fields populated. | Query returns at least 1 row with all columns present. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for app, user, activity, dlp_file, policy, dlp_profile, dlp_rule, from_user, to_user, event_count, action sorted by event_count desc. | — |

## Expected Results

- Query returns at least 1 row with all columns present.

## Notes

Migrated from TestRail C48861915. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
