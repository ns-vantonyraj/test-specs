---
schema_version: 1
id: TC-2065
title: 'Validate Data Discrepancy on Alerts by Location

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
    name: TestCisoDashboardWidgets::test_alerts_by_location_widget
traceability:
  covers:
  - C2462372
  jira: []
---

## Objective

Validate Data Discrepancy on Alerts by Location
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Source City, Alerts Source Location |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Source City, Alerts Source Location
- Measures - Alerts

## Notes

Migrated from TestRail C2462372. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
