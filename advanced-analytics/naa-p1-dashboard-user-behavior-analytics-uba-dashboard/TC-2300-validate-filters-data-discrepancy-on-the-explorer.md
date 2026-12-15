---
schema_version: 1
id: TC-2300
title: 'Validate Filters Data Discrepancy on the explorer of Proximity Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462724
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Proximity Alerts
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
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions:  Alerts User, Alerts Application,  Alerts Application Instance ID, Alerts Source Country,Alerts Source City, Alerts Proximity - Last Country, Alerts Event Date |
| 3 | Álerts Event Date | Measures - Alerts #Alerts |
| 4 | Álerts Alert Name | — |
| 5 | Álerts User | — |
| 6 | Álerts Application | — |
| 7 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions:  Alerts User, Alerts Application,  Alerts Application Instance ID, Alerts Source Country,Alerts Source City, Alerts Proximity - Last Country, Alerts Event Date
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462724. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
