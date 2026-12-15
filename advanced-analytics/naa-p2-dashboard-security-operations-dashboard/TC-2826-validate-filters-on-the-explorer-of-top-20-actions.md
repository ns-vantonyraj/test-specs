---
schema_version: 1
id: TC-2826
title: 'Validate Filters on the explorer of Top 20 Actions by # Alerts widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463875
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 Actions by # Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Action |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Action | — |
| 5 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Action
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2463875. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
