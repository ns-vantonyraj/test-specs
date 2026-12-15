---
schema_version: 1
id: TC-2245
title: 'Validate Data Discrepancy on DLP Severity by App Instance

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
    name: TestDLPIncidentsStatusMonitoringDashboardWidgets::test_dlp_severity_by_app_instance_widget
traceability:
  covers:
  - C2462668
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Severity by App Instance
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
| 2 | On the widget click the hamburger button | Dimensions - Incidents Applications Instance ID, Incidents DLP Incident Severity Status |
| 3 | Click on Explore Data from here option | Measures - Incidents #DLP Incidents |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Incidents Applications Instance ID, Incidents DLP Incident Severity Status
- Measures - Incidents #DLP Incidents

## Notes

Migrated from TestRail C2462668. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
