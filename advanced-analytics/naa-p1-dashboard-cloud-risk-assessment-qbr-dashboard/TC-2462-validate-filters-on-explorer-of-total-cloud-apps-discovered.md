---
schema_version: 1
id: TC-2462
title: Validate Filters on explorer of Total Cloud Apps Discovered Widget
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
  - C2462888
  jira: []
---

## Objective

Validate Filters on explorer of Total Cloud Apps Discovered Widget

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
| 2 | Update the values on the filter: | Measures - Applications |
| 3 | Page Events Event Date Required | — |
| 4 | Page Events CCL | — |
| 5 | Page Events Access Method | — |
| 6 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Measures - Applications

## Notes

Migrated from TestRail C2462888. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
