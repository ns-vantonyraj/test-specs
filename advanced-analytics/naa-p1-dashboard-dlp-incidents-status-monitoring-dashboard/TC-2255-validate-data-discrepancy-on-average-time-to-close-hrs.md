---
schema_version: 1
id: TC-2255
title: 'Validate Data Discrepancy on Average Time to Close (hrs)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Incidents Status Monitoring  Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/dlp_incidents_status_monitoring_dashboard_test.py
    name: TestDLPIncidentsStatusMonitoringDashboardWidgets::test_average_time_to_close_widget
traceability:
  covers:
  - C2462678
  jira: []
---

## Objective

Validate Data Discrepancy on Average Time to Close (hrs)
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
| 2 | On the widget click the hamburger button | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents Object Name,  Incidents DLP Incident Status, Incidents Historical DLP Incident Status, Incidents Historical DLP Incident Status Last updated time, Resolution Time (Hours) |
| 3 | Click on Explore Data from here option | Calculations - Resolution Time (Days), Unique Resolution Time, Total time to Resolution/Close, Mean |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents Object Name,  Incidents DLP Incident Status, Incidents Historical DLP Incident Status, Incidents Historical DLP Incident Status Last updated time, Resolution Time (Hours)
- Calculations - Resolution Time (Days), Unique Resolution Time, Total time to Resolution/Close, Mean

## Notes

Migrated from TestRail C2462678. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
