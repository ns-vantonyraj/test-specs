---
schema_version: 1
id: TC-3077
title: "Validate Data Discrepancy on IaaS Alerts Heat Map - Accounts x Resource Category\n widget"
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
  - C2464127
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS Alerts Heat Map - Accounts x Resource Category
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts CSA Resource Category |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Resource Category
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464127. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
