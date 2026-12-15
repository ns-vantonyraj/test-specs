---
schema_version: 1
id: TC-2086
title: Validate Filters on Users widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462393
  jira: []
---

## Objective

Validate Filters on Users widget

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
| 3 | Application Events Event Date | — |
| 4 | Application Events Application | — |
| 5 | Application Events Sanctioned (Yes / No) | — |
| 6 | Application Events Organization Unit Level1 | — |

## Expected Results

- Widget data should show :
- Measures - Users

## Notes

Migrated from TestRail C2462393. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
