---
schema_version: 1
id: TC-1904
title: 'Validate filters on Top 10 Categories by Total Bytes

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Usage Summary-Dashboard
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
  - C2462164
  jira: []
---

## Objective

Validate filters on Top 10 Categories by Total Bytes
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
| 2 | Update the values on the filter: | Dimensions - Page Events CCL, Page Events Category, Pivot Ranks Pivot Rank |
| 3 | Page Events Event Date | Measures -  Page Events Sum - Total Bytes |
| 4 | Pivot Ranks Pivot Rank Limit | — |
| 5 | Pivot Ranks Pivot Ranked Dimension | — |
| 6 | Pivot Ranks Pivot Ranked Measure | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events CCL, Page Events Category, Pivot Ranks Pivot Rank
- Measures -  Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462164. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
