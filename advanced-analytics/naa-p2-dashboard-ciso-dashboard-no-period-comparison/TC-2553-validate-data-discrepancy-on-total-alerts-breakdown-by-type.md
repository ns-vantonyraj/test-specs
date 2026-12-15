---
schema_version: 1
id: TC-2553
title: Validate Data Discrepancy on Total Alerts Breakdown by Type widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463602
  jira: []
---

## Objective

Validate Data Discrepancy on Total Alerts Breakdown by Type widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | — |
| 2 | On the widget click the hamburger button | — |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2463602. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
