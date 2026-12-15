---
schema_version: 1
id: TC-1804
title: 'Validate Filters on explorer of Activity in AI Apps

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
  - C2461986
  jira: []
---

## Objective

Validate Filters on explorer of Activity in AI Apps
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
| 2 | Update the values on the filter: | Dimensions- Application, Login Successful |
| 3 | Application Events Event Date | Measures - Events |
| 4 | Pivot Ranks Pivot Rank Limit | — |
| 5 | Pivot Ranks Pivot Ranked Measure | — |
| 6 | Pivot Ranks Pivot Ranked Dimension | — |
| 7 | Application Events Application | — |
| 8 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions- Application, Login Successful
- Measures - Events

## Notes

Migrated from TestRail C2461986. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
