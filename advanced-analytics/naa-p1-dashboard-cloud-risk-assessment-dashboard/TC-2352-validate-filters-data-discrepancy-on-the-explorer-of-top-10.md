---
schema_version: 1
id: TC-2352
title: 'Validate Filters Data Discrepancy on the explorer of Top 10 Policies by # of DLP Alerts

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
  - C2462777
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Top 10 Policies by # of DLP Alerts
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
| 2 | Update the values on the filter: | Dimensions: Alerts Policy Name |
| 3 | Álerts Alert Type | Measures : Alerts #Alerts |
| 4 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Policy Name
- Measures : Alerts #Alerts

## Notes

Migrated from TestRail C2462777. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
