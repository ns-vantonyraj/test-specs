---
schema_version: 1
id: TC-1734
title: Validate Data Discrepancy on Sensitive Data Movement to Unmanaged Applications widget
product: Advanced Analytics
feature: NAA P2 Dashboard Application Category Dashboard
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
  - C2457927
  jira: []
---

## Objective

Validate Data Discrepancy on Sensitive Data Movement to Unmanaged Applications widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alert Applications, Pivot Ranks |
| 3 | Click on Explore Data from here option | Measures - Application Event Sum - File Size |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Applications, Pivot Ranks
- Measures - Application Event Sum - File Size

## Notes

Migrated from TestRail C2457927. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
