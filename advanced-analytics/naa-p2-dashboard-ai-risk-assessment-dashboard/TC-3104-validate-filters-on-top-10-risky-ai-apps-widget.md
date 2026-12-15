---
schema_version: 1
id: TC-3104
title: Validate Filters on Top 10 Risky AI Apps  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464154
  jira: []
---

## Objective

Validate Filters on Top 10 Risky AI Apps  widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Application |
| 3 | Page Events Event Date | Measures - Application Events #Applications |
| 4 | Page Events CCL | — |
| 5 | Page Events Category | — |
| 6 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application
- Measures - Application Events #Applications

## Notes

Migrated from TestRail C2464154. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
