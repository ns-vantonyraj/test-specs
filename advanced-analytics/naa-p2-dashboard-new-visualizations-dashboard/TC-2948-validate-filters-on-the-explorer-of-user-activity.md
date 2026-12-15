---
schema_version: 1
id: TC-2948
title: Validate Filters on the explorer of  User Activity by Sessions, Applications and Total Bytes  Widget
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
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
  - C2463997
  jira: []
---

## Objective

Validate Filters on the explorer of  User Activity by Sessions, Applications and Total Bytes  Widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events #Users |
| 3 | Page Events Event Date | Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes, App Count 99th Percentile, Session Count 99th Percentile |

## Expected Results

- Widget data should show :
- Dimensions - Page Events #Users
- Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes, App Count 99th Percentile, Session Count 99th Percentile

## Notes

Migrated from TestRail C2463997. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
