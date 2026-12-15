---
schema_version: 1
id: TC-2301
title: 'Validate Data Discrepancy on Proximity Alerts Country Flow (Source Country | Destination Country)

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
  - C2462725
  jira: []
---

## Objective

Validate Data Discrepancy on Proximity Alerts Country Flow (Source Country | Destination Country)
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
| 2 | On the widget click the hamburger button | Dimensions:  Alerts Source Country,Alerts Source City, Alerts Source Region/State, Alerts User, Alerts Proximity - Last City,  Alerts Event Date |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions:  Alerts Source Country,Alerts Source City, Alerts Source Region/State, Alerts User, Alerts Proximity - Last City,  Alerts Event Date
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462725. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
