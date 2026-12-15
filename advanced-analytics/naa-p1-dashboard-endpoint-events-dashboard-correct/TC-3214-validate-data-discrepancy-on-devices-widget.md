---
schema_version: 1
id: TC-3214
title: 'Validate Data Discrepancy on #Devices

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
    name: TestEndpointEventsDashboardWidgets::test_devices_widget
traceability:
  covers:
  - C2464434
  jira: []
---

## Objective

Validate Data Discrepancy on #Devices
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
| 2 | On the widget click the hamburger button | Measures - Count of USB device ID |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Count of USB device ID

## Notes

Migrated from TestRail C2464434. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
