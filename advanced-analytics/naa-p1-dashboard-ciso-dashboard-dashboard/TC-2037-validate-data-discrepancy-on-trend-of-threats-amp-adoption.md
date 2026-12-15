---
schema_version: 1
id: TC-2037
title: 'Validate Data Discrepancy on Trend of Threats &amp; Adoption (past 12 weeks)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/ciso_dashboard_test.py
    name: TestCisoDashboardWidgets::test_trend_of_threats_and_adoption_past_12_weeks_widget
traceability:
  covers:
  - C2462344
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Threats &amp; Adoption (past 12 weeks)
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
| 2 | On the widget click the hamburger button | Dimensions- Alerts Event Week |
| 3 | Click on Explore Data from here option | Measures - Alerts, Policies, Page Events Users, Page Events Applications |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions- Alerts Event Week
- Measures - Alerts, Policies, Page Events Users, Page Events Applications

## Notes

Migrated from TestRail C2462344. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
