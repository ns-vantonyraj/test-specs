---
schema_version: 1
id: TC-2947
title: Validate Data Discrepancy onUser Activity by Sessions, Applications and Total Bytes widget
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463996
  jira: []
---

## Objective

Validate Data Discrepancy onUser Activity by Sessions, Applications and Total Bytes widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Page Events #Users |
| 3 | Click on Explore Data from here option | Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes, App Count 99th Percentile, Session Count 99th Percentile |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events #Users
- Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes, App Count 99th Percentile, Session Count 99th Percentile

## Notes

Migrated from TestRail C2463996. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
