---
schema_version: 1
id: TC-3523
title: Top 10 DLP Rules Hit widget returns data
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
    name: TestEmailDlpWidgetSmoke::test_widget_top_10_dlp_rules_hit
traceability:
  covers:
  - C48861910
  jira: []
---

## Objective

Top 10 DLP Rules Hit widget returns data

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send alert events with dlp_rule and dlp_rule_severity populated. | Query returns at least 1 row. |
| 2 | Wait for ingestion. | — |
| 3 | Query Looker for event_count, dlp_rule, dlp_rule_severity, limit 10, sorted desc. | — |

## Expected Results

- Query returns at least 1 row.

## Notes

Migrated from TestRail C48861910. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Email DLP Insights.
