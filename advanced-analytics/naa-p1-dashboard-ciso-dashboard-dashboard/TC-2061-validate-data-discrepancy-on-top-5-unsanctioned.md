---
schema_version: 1
id: TC-2061
title: 'Validate Data Discrepancy on Top 5 Unsanctioned Applications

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
    name: TestCisoDashboardWidgets::test_top_5_unsanctioned_applications_widget
traceability:
  covers:
  - C2462368
  jira: []
---

## Objective

Validate Data Discrepancy on Top 5 Unsanctioned Applications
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
| 2 | On the widget click the hamburger button | Dimensions - Page Events Application |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum - Bytes Uploaded (GB), Page Events Sum - Bytes Downloaded(GB), Page Events Sum - Total Bytes(GB), |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application
- Measures - Page Events Sum - Bytes Uploaded (GB), Page Events Sum - Bytes Downloaded(GB), Page Events Sum - Total Bytes(GB),

## Notes

Migrated from TestRail C2462368. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
