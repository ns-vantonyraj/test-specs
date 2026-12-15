---
schema_version: 1
id: TC-2469
title: Validate Data Discrepancy on Risky Apps - Monthly App Count Widget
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
  - C2462895
  jira: []
---

## Objective

Validate Data Discrepancy on Risky Apps - Monthly App Count Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Event Month |
| 3 | Click on Explore Data from here option | Measures - Applications |
| 4 | Validate data | Calculations - % of Previous, %Change |

## Expected Results

- Widget data should show :
- Dimensions - Event Month
- Measures - Applications
- Calculations - % of Previous, %Change

## Notes

Migrated from TestRail C2462895. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
