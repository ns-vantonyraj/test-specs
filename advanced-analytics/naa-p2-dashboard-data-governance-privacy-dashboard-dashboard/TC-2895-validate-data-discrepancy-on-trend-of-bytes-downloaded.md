---
schema_version: 1
id: TC-2895
title: Validate Data Discrepancy on Trend of Bytes Downloaded by Application Score (CCL) widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463944
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Bytes Downloaded by Application Score (CCL) widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events Sum - Bytes Downloaded |
| 3 | Click on Explore Data from here option | Dimensions - Page Events CCL |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Bytes Downloaded
- Dimensions - Page Events CCL

## Notes

Migrated from TestRail C2463944. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
