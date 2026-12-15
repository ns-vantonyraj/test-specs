---
schema_version: 1
id: TC-3184
title: Validate Data Discrepancy on Inline DLP Policies Alert Trend widget
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Policies Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/dlp_policies_dashboard_test.py
    name: TestDlpPoliciesDashboardWidgets::test_inline_dlp_policies_alert_trend_widget
traceability:
  covers:
  - C2464404
  jira: []
---

## Objective

Validate Data Discrepancy on Inline DLP Policies Alert Trend widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Alerts DLP Rule Severity |
| 3 | Click on Explore Data from here option | Measures - Alerts # Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Rule Severity
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464404. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
