---
schema_version: 1
id: TC-1822
title: 'Validate Filters on the explorer of Coaching Policies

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
  - C2462004
  jira: []
---

## Objective

Validate Filters on the explorer of Coaching Policies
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
| 2 | Update the values on the filter: | Dimensions - Event Week, |
| 3 | Alerts Event Date | Measures - Events |
| 4 | Alerts Action | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Policy Name | — |
| 7 | Alerts Application | — |
| 8 | Alerts Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Week,
- Measures - Events

## Notes

Migrated from TestRail C2462004. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
