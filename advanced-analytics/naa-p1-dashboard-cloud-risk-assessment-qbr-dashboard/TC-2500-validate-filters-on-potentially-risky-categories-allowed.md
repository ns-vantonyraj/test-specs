---
schema_version: 1
id: TC-2500
title: Validate Filters on Potentially Risky Categories (Allowed) widget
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
  - C2462926
  jira: []
---

## Objective

Validate Filters on Potentially Risky Categories (Allowed) widget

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
| 2 | Update the values on the filter: | Dimensions - Category |
| 3 | Page Events Event Date Required | Measures - Sum Total Bytes |
| 4 | Page Events Category | — |
| 5 | Page Events Access Method | — |
| 6 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Category
- Measures - Sum Total Bytes

## Notes

Migrated from TestRail C2462926. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
