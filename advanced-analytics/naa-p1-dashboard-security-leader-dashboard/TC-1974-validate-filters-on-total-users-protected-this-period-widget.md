---
schema_version: 1
id: TC-1974
title: "Validate Filters on Total Users protected this period\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Leader-Dashboard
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
  - C2462234
  jira: []
---

## Objective

Validate Filters on Total Users protected this period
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
| 2 | Update the values on the filter: | Measures - Users |
| 3 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Users

## Notes

Migrated from TestRail C2462234. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Leader-Dashboard.
