---
schema_version: 1
id: TC-2705
title: Validate Data Discrepancy on Objects with sensitive data by app and instance widget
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
  - C2463754
  jira: []
---

## Objective

Validate Data Discrepancy on Objects with sensitive data by app and instance widget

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
| 2 | On the widget click the hamburger button | Measures -Alerts #Objects |
| 3 | Click on Explore Data from here option | Dimensions - Alerts Application ,Alerts Application Instance ID |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -Alerts #Objects
- Dimensions - Alerts Application ,Alerts Application Instance ID

## Notes

Migrated from TestRail C2463754. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
