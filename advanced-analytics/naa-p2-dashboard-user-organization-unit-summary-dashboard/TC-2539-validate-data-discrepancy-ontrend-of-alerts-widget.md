---
schema_version: 1
id: TC-2539
title: Validate Data Discrepancy onTrend of Alerts widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463588
  jira: []
---

## Objective

Validate Data Discrepancy onTrend of Alerts widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Event Week |
| 3 | Click on Explore Data from here option | Measures -  Alerts #Alerts, #Policy Alerts, #Malicious Sites, #Malware Alerts, #Anomaly Alerts, #DLP Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Event Week
- Measures -  Alerts #Alerts, #Policy Alerts, #Malicious Sites, #Malware Alerts, #Anomaly Alerts, #DLP Alerts

## Notes

Migrated from TestRail C2463588. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
