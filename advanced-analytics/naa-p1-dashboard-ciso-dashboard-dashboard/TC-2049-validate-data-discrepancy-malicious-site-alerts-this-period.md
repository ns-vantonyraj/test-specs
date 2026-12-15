---
schema_version: 1
id: TC-2049
title: 'Validate Data Discrepancy Malicious Site Alerts this period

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
    name: TestCisoDashboardWidgets::test_malicious_site_alerts_this_period_widget
traceability:
  covers:
  - C2462356
  jira: []
---

## Objective

Validate Data Discrepancy Malicious Site Alerts this period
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
| 2 | On the widget click the hamburger button | Dimensions - Period Name |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | Calculations - Refernce Period, Difference, Previous Period |

## Expected Results

- Widget data should show :
- Dimensions - Period Name
- Measures - Alerts
- Calculations - Refernce Period, Difference, Previous Period

## Notes

Migrated from TestRail C2462356. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
