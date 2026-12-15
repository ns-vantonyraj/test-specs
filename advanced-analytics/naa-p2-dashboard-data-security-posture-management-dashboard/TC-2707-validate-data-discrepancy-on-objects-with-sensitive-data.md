---
schema_version: 1
id: TC-2707
title: Validate Data Discrepancy on Objects with sensitive data by region widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Security Posture Management Dashboard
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
  - C2463756
  jira: []
---

## Objective

Validate Data Discrepancy on Objects with sensitive data by region widget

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
| 2 | On the widget click the hamburger button | Measures -Alerts #Alerts , Alerts #Objects |
| 3 | Click on Explore Data from here option | Dimensions - Alerts Destination Location , Alerts Destination Country |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -Alerts #Alerts , Alerts #Objects
- Dimensions - Alerts Destination Location , Alerts Destination Country

## Notes

Migrated from TestRail C2463756. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
