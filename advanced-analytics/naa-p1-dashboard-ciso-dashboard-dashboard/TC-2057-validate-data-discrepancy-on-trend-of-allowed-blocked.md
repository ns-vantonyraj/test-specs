---
schema_version: 1
id: TC-2057
title: 'Validate Data Discrepancy on Trend of Allowed/Blocked Traffic (past 90 days)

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
    name: TestCisoDashboardWidgets::test_trend_of_allowed_blocked_traffic_past_90_days_widget
traceability:
  covers:
  - C2462364
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Allowed/Blocked Traffic (past 90 days)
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
| 2 | On the widget click the hamburger button | Dimensions - Page Events Event Week |
| 3 | Click on Explore Data from here option | Measures - Page Events Sum Total Bytes(GB), Alerts Sum Total Bytes(GB), Alerts Sum File Size (GB), Total Blocked Bytes (GB) |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures - Page Events Sum Total Bytes(GB), Alerts Sum Total Bytes(GB), Alerts Sum File Size (GB), Total Blocked Bytes (GB)

## Notes

Migrated from TestRail C2462364. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
