---
schema_version: 1
id: TC-3039
title: 'Validate Data Discrepancy onDLP Alert Trending by #Objects widget'
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS DLP Scan Dashboard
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
  - C2464089
  jira: []
---

## Objective

Validate Data Discrepancy onDLP Alert Trending by #Objects widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alert Event Week, Alerts Alert Name |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts, Alerts #objects |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Event Week, Alerts Alert Name
- Measures - Alerts #Alerts, Alerts #objects

## Notes

Migrated from TestRail C2464089. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
