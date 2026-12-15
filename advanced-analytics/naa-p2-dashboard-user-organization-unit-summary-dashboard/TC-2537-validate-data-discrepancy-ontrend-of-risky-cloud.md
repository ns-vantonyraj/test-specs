---
schema_version: 1
id: TC-2537
title: Validate Data Discrepancy onTrend of Risky Cloud Applications &amp; Bytes widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463586
  jira: []
---

## Objective

Validate Data Discrepancy onTrend of Risky Cloud Applications &amp; Bytes widget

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
| 2 | On the widget click the hamburger button | Dimensions - Page Event Week |
| 3 | Click on Explore Data from here option | Measures -  Risky Applications, Page Events Sum - Total Bytes, Risky Bytes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Event Week
- Measures -  Risky Applications, Page Events Sum - Total Bytes, Risky Bytes

## Notes

Migrated from TestRail C2463586. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
