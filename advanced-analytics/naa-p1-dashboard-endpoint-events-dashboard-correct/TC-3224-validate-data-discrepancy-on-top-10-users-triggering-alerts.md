---
schema_version: 1
id: TC-3224
title: 'Validate Data Discrepancy on Top 10 Users Triggering Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/endpoint_events_dashboard_test.py
    name: TestEndpointEventsDashboardWidgets::test_top_10_users_triggering_alerts_widget
traceability:
  covers:
  - C2464444
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Users Triggering Alerts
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
| 2 | On the widget click the hamburger button | Dimension - Endpoint Events Username |
| 3 | Click on Explore Data from here option | Measures - Endpoint Events  #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Endpoint Events Username
- Measures - Endpoint Events  #Alerts

## Notes

Migrated from TestRail C2464444. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
