---
schema_version: 1
id: TC-3083
title: Validate Data Discrepancy on IaaS CSA Alerts by Region Widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS CSA Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464133
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS CSA Alerts by Region Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts CSA Region Name |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | Calculations- CSA Region Name, #Alerts |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Region Name
- Measures - Alerts #Alerts
- Calculations- CSA Region Name, #Alerts

## Notes

Migrated from TestRail C2464133. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
