---
schema_version: 1
id: TC-2464
title: Validate Filters on explorer of Cloud App Count by CCL Widget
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
  - C2462890
  jira: []
---

## Objective

Validate Filters on explorer of Cloud App Count by CCL Widget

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
| 2 | Update the values on the filter: | Dimensions - CCL |
| 3 | Page Events Event Date Required | Measures - Applications |
| 4 | Page Events Access Method | — |
| 5 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - CCL
- Measures - Applications

## Notes

Migrated from TestRail C2462890. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
