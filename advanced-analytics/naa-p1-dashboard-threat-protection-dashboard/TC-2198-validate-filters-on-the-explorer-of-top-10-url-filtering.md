---
schema_version: 1
id: TC-2198
title: 'Validate Filters on the explorer of Top 10 URL Filtering Categories

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462614
  jira: []
---

## Objective

Validate Filters on the explorer of Top 10 URL Filtering Categories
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
| 2 | Update the values on the filter: | Dimensions: Alerts Category |
| 3 | Alerts Event Date | Measures : Alerts #Alerts, Alerts #Users |
| 4 | Alerts Activity | — |
| 5 | Alerts Action | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Category
- Measures : Alerts #Alerts, Alerts #Users

## Notes

Migrated from TestRail C2462614. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
