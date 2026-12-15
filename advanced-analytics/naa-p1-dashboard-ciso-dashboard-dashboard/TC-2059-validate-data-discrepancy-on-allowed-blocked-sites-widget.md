---
schema_version: 1
id: TC-2059
title: "Validate Data Discrepancy on Allowed/Blocked Sites\r\nwidget"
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
    name: TestCisoDashboardWidgets::test_allowed_blocked_sites_widget
traceability:
  covers:
  - C2462366
  jira: []
---

## Objective

Validate Data Discrepancy on Allowed/Blocked Sites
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Category |
| 3 | Click on Explore Data from here option | Measures - Alerts Alerts , Alerts Sites Page Events Events, Page Events Sites |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Category
- Measures - Alerts Alerts , Alerts Sites Page Events Events, Page Events Sites

## Notes

Migrated from TestRail C2462366. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
