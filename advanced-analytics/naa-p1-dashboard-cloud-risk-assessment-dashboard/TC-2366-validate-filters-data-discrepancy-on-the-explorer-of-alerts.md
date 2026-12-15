---
schema_version: 1
id: TC-2366
title: 'Validate Filters Data Discrepancy on the explorer of Alerts by Location

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462791
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Alerts by Location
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
| 2 | Update the values on the filter: | Dimensions: Alerts Source Location,Alerts Source City |
| 3 | Álerts Source City | Measures - Alerts #Alerts |
| 4 | Álerts Sum - Total Bytes | — |
| 5 | Álerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Source Location,Alerts Source City
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2462791. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
