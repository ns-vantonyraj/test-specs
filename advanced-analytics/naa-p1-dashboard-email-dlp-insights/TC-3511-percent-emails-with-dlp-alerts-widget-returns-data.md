---
schema_version: 1
id: TC-3511
title: Percent Emails With DLP Alerts widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_pct_emails_with_dlp_alerts
traceability:
  covers:
  - C48861898
  jira: []
---

## Objective

Percent Emails With DLP Alerts widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send a mix of DLP-flagged and clean app events. | Query returns non-empty results and total_email_count > 0. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker with dynamic fields dlp_alert_email_count (sum filtered on alert_type=DLP) and total_email_count (unfiltered sum). | — |

## Expected Results

- Query returns non-empty results and total_email_count > 0.

## Notes

Migrated from TestRail C48861898. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
