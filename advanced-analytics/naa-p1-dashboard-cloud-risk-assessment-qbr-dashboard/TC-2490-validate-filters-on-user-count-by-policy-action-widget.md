---
schema_version: 1
id: TC-2490
title: Validate Filters on User Count by Policy Action widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462916
  jira: []
---

## Objective

Validate Filters on User Count by Policy Action widget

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
| 2 | Update the values on the filter: | Dimensions - Action |
| 3 | Álerts Event Date Required | Measures - Users |
| 4 | Álerts Alert Type | — |
| 5 | Álerts Application | — |
| 6 | Álerts File Password Protected (Yes / No) | — |
| 7 | Álerts Access Method | — |
| 8 | Álerts User | — |
| 9 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Action
- Measures - Users

## Notes

Migrated from TestRail C2462916. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
