---
schema_version: 1
id: TC-3228
title: 'Validate Data Discrepancy on Files Triggering Alerts &amp; Action Taken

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
    name: TestEndpointEventsDashboardWidgets::test_files_triggering_alerts_and_action_taken_widget
traceability:
  covers:
  - C2464448
  jira: []
---

## Objective

Validate Data Discrepancy on Files Triggering Alerts &amp; Action Taken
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
| 2 | On the widget click the hamburger button | Dimension - Endpoint Events Event Destination File Name, Endpoint Events File Type, Endpoint Events File origin, Endpoint Events Action |
| 3 | Click on Explore Data from here option | Measures - Endpoint Events #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Endpoint Events Event Destination File Name, Endpoint Events File Type, Endpoint Events File origin, Endpoint Events Action
- Measures - Endpoint Events #Alerts

## Notes

Migrated from TestRail C2464448. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
