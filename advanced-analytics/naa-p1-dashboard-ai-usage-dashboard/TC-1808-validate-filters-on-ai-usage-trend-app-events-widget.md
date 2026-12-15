---
schema_version: 1
id: TC-1808
title: 'Validate Filters on AI Usage Trend (App Events)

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
  - C2461990
  jira: []
---

## Objective

Validate Filters on AI Usage Trend (App Events)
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
| 2 | Update the values on the filter: | Dimensions - Application, Event Week |
| 3 | Application Events Event Date | Measures - Events |
| 4 | Application Events Application | — |
| 5 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Event Week
- Measures - Events

## Notes

Migrated from TestRail C2461990. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
