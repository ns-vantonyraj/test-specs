---
schema_version: 1
id: TC-2479
title: Validate Data Discrepancy on Top Unmanaged/Unsanctioned Apps Breakdown by Activity, Risk, and Policy
  Action Widget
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
  - C2462905
  jira: []
---

## Objective

Validate Data Discrepancy on Top Unmanaged/Unsanctioned Apps Breakdown by Activity, Risk, and Policy Action Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Activity, Activity Risk, Policy Action |
| 3 | Click on Explore Data from here option | Measures - Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Activity, Activity Risk, Policy Action
- Measures - Events

## Notes

Migrated from TestRail C2462905. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
