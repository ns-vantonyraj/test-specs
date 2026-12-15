---
schema_version: 1
id: TC-2287
title: 'Validate Data Discrepancy on Suspicious Data Movement

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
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
  - C2462711
  jira: []
---

## Objective

Validate Data Discrepancy on Suspicious Data Movement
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
| 2 | On the widget click the hamburger button | Dimensions: Alerts Event Date, Alerts User, Alerts Activity, Alerts UBA AP1,Alerts UBA Inst1,Alerts UBA AP2, Alerts UBA Inst2 |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Event Date, Alerts User, Alerts Activity, Alerts UBA AP1,Alerts UBA Inst1,Alerts UBA AP2, Alerts UBA Inst2
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462711. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
