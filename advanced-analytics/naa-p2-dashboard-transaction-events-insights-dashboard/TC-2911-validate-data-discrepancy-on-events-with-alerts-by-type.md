---
schema_version: 1
id: TC-2911
title: Validate Data Discrepancy on Events with Alerts by Type widget
product: Advanced Analytics
feature: NAA P2 Dashboard Transaction Events Insights Dashboard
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
  - C2463960
  jira: []
---

## Objective

Validate Data Discrepancy on Events with Alerts by Type widget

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
| 2 | On the widget click the hamburger button | Measures - Transaction Events #Events |
| 3 | Click on Explore Data from here option | 2.Dimensions - Transaction Event Alert Type |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events #Events
- 2.Dimensions - Transaction Event Alert Type

## Notes

Migrated from TestRail C2463960. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events Insights Dashboard.
