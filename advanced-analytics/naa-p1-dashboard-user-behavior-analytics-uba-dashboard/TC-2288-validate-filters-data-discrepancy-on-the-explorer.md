---
schema_version: 1
id: TC-2288
title: 'Validate Filters Data Discrepancy on the explorer of Suspicious Data Movement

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
  - C2462712
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Suspicious Data Movement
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
| 2 | Update the values on the filter: | Dimensions: Alerts Event Date, Alerts User, Alerts Activity, Alerts UBA AP1,Alerts UBA Inst1,Alerts UBA AP2, Alerts UBA Inst2 |
| 3 | Álerts Event Date | Measures - Alerts #Alerts |
| 4 | Álerts Alert Name | — |
| 5 | Álerts Type | — |
| 6 | Álerts UBA Inst1 | — |
| 7 | Álerts UBA Inst2 | — |
| 8 | Álerts User | — |
| 9 | Álerts Application | — |
| 10 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Event Date, Alerts User, Alerts Activity, Alerts UBA AP1,Alerts UBA Inst1,Alerts UBA AP2, Alerts UBA Inst2
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462712. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
