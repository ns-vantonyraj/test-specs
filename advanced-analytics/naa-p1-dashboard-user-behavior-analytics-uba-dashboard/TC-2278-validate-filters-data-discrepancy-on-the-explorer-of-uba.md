---
schema_version: 1
id: TC-2278
title: 'Validate Filters Data Discrepancy on the explorer of UBA Alert Details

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
  - C2462702
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of UBA Alert Details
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
| 2 | Update the values on the filter: | Dimensions: Alerts Alert Name, Alerts Application, Alerts Application Instance ID |
| 3 | Álerts Alert Type | Measures - Alerts #Alerts |
| 4 | Álerts Event Date | — |
| 5 | Álerts Alert Name | — |
| 6 | Álerts Access Method | — |
| 7 | Álerts User | — |
| 8 | Álerts Application | — |
| 9 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Alert Name, Alerts Application, Alerts Application Instance ID
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462702. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
