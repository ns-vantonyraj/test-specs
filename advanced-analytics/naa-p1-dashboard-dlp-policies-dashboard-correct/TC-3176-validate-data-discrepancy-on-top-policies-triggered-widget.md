---
schema_version: 1
id: TC-3176
title: "Validate Data Discrepancy on Top Policies Triggered \nwidget"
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
    name: TestDlpPoliciesDashboardWidgets::test_top_policies_triggered_widget
traceability:
  covers:
  - C2464396
  jira: []
---

## Objective

Validate Data Discrepancy on Top Policies Triggered 
widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts policy name , Pivot Ranks pivot Rank |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts policy name , Pivot Ranks pivot Rank
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464396. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
