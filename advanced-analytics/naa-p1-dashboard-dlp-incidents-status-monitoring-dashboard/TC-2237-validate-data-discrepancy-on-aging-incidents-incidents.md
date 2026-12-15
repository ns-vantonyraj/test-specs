---
schema_version: 1
id: TC-2237
title: 'Validate Data Discrepancy on Aging Incidents - Incidents Not Updated &gt; 7 Days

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
    name: TestDLPIncidentsStatusMonitoringDashboardWidgets::test_aging_incidents_not_updated_7_days_widget
traceability:
  covers:
  - C2462660
  jira: []
---

## Objective

Validate Data Discrepancy on Aging Incidents - Incidents Not Updated &gt; 7 Days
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
| 2 | On the widget click the hamburger button | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time, Current Timestamp |
| 3 | Click on Explore Data from here option | Calculations - Last Status Update time(Days), Aging Incident |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time, Current Timestamp
- Calculations - Last Status Update time(Days), Aging Incident

## Notes

Migrated from TestRail C2462660. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
