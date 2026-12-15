---
schema_version: 1
id: TC-2235
title: 'Validate Data Discrepancy on Top Open DLP Incidents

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
    name: TestDLPIncidentsStatusMonitoringDashboardWidgets::test_top_open_dlp_incidents_widget
traceability:
  covers:
  - C2462658
  jira: []
---

## Objective

Validate Data Discrepancy on Top Open DLP Incidents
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
| 2 | On the widget click the hamburger button | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time

## Notes

Migrated from TestRail C2462658. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
