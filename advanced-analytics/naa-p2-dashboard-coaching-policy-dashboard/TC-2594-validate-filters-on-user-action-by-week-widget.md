---
schema_version: 1
id: TC-2594
title: Validate Filters on User action by week widget
product: Advanced Analytics
feature: NAA P2 Dashboard Coaching Policy Dashboard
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
  - C2463643
  jira: []
---

## Objective

Validate Filters on User action by week widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures - Alerts # Users |
| 3 | — | Dimensions - Alerts Action, Alerts Event Week |

## Expected Results

- Widget data should show :
- Measures - Alerts # Users
- Dimensions - Alerts Action, Alerts Event Week

## Notes

Migrated from TestRail C2463643. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Coaching Policy Dashboard.
