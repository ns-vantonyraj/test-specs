---
schema_version: 1
id: TC-2813
title: Validate Data Discrepancy onTotal Files with DLP detected this period widget
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463862
  jira: []
---

## Objective

Validate Data Discrepancy onTotal Files with DLP detected this period widget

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
| 2 | On the widget click the hamburger button | Dimensions - Period Over Period Period Name |
| 3 | Click on Explore Data from here option | Measures - #Objects With DLP |
| 4 | Validate data | Calculations- Difference, Reference Period, Previous Period |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - #Objects With DLP
- Calculations- Difference, Reference Period, Previous Period

## Notes

Migrated from TestRail C2463862. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
