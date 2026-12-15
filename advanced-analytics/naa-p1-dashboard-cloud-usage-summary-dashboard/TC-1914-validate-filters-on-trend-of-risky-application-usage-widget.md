---
schema_version: 1
id: TC-1914
title: 'Validate Filters on Trend of Risky Application Usage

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
  - C2462174
  jira: []
---

## Objective

Validate Filters on Trend of Risky Application Usage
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
| 2 | Update the values on the filter: | Dimensions - Page Events Event Week |
| 3 | Page Events Event Date | Measures -  Page Events #Applications, Page Events #Users |
| 4 | Page Events CCL | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures -  Page Events #Applications, Page Events #Users

## Notes

Migrated from TestRail C2462174. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
