---
schema_version: 1
id: TC-3110
title: Validate Filters on AI Apps Used by CCL Score  widget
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
  - C2464160
  jira: []
---

## Objective

Validate Filters on AI Apps Used by CCL Score  widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Application, Page Events CCL |
| 3 | Page Events Event Date | — |
| 4 | Page Events Category | — |
| 5 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application, Page Events CCL

## Notes

Migrated from TestRail C2464160. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
