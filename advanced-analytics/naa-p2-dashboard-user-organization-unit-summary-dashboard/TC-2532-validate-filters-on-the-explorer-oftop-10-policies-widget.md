---
schema_version: 1
id: TC-2532
title: Validate Filters on the explorer ofTop 10 Policies widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463581
  jira: []
---

## Objective

Validate Filters on the explorer ofTop 10 Policies widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name |
| 3 | Alerts Alert Type | Measures -  Alerts Sum - DLP Rule Count, Alerts #Application, Alerts #Alerts |
| 4 | Alerts Policy Name | — |
| 5 | Alerts Event Date | — |
| 6 | Alerts User | — |
| 7 | Alerts User Group | — |
| 8 | Alerts Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name
- Measures -  Alerts Sum - DLP Rule Count, Alerts #Application, Alerts #Alerts

## Notes

Migrated from TestRail C2463581. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
