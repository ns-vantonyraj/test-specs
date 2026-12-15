---
schema_version: 1
id: TC-2454
title: Validate Filters on Risky Apps - Monthly App Count widget
product: Advanced Analytics
feature: NAA P1 Dashboard Security Architect Dashboard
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
  - C2462880
  jira: []
---

## Objective

Validate Filters on Risky Apps - Monthly App Count widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Page Events Event Month |
| 3 | Page Events CCL | Measures - Page Events #Applications, % of Previous, %Change |
| 4 | Page Events Event Date | — |
| 5 | Page Events Sanctioned (Yes / No) | — |
| 6 | Page Events Access Method | — |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Event Month
- Measures - Page Events #Applications, % of Previous, %Change

## Notes

Migrated from TestRail C2462880. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Architect Dashboard.
