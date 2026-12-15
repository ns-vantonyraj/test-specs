---
schema_version: 1
id: TC-1818
title: 'Validate Filter on the explorer of Details on App Events

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462000
  jira: []
---

## Objective

Validate Filter on the explorer of Details on App Events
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
| 2 | Update the values on the filter: | Dimensions - Application, Instacne ID, Instance Name, Instance Tags, Category, Alets(Yes,No), Policy Name, Action, Activity |
| 3 | Application Events Event Date | Measures - Events, Users |
| 4 | Application Events Application | — |
| 5 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Instacne ID, Instance Name, Instance Tags, Category, Alets(Yes,No), Policy Name, Action, Activity
- Measures - Events, Users

## Notes

Migrated from TestRail C2462000. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
