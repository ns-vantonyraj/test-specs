---
schema_version: 1
id: TC-2499
title: Validate Data Discrepancy on Potentially Risky Categories (Allowed) widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462925
  jira: []
---

## Objective

Validate Data Discrepancy on Potentially Risky Categories (Allowed) widget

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
| 2 | On the widget click the hamburger button | Dimensions - Category |
| 3 | Click on Explore Data from here option | Measures - Sum Total Bytes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Category
- Measures - Sum Total Bytes

## Notes

Migrated from TestRail C2462925. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
