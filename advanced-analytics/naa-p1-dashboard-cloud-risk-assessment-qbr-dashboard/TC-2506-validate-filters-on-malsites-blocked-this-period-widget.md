---
schema_version: 1
id: TC-2506
title: Validate Filters on Malsites blocked this period Widget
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
  - C2462932
  jira: []
---

## Objective

Validate Filters on Malsites blocked this period Widget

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
| 2 | Update the values on the filter: | Measures - sites |
| 3 | Álerts Event Date Required | — |
| 4 | Álerts Alert Type | — |
| 5 | Álerts Action | — |
| 6 | Álerts Sanctioned (Yes / No) | — |
| 7 | Álerts User | — |
| 8 | Álerts Access Method | — |

## Expected Results

- Widget data should show :
- Measures - sites

## Notes

Migrated from TestRail C2462932. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
