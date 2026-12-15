---
schema_version: 1
id: TC-2093
title: Validate Data Discrepancy on Trend of Files Uploaded/Downloaded widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462400
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Files Uploaded/Downloaded widget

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
| 2 | On the widget click the hamburger button | Dimension - Event Week |
| 3 | Click on Explore Data from here option | Measures - Upload File Sizes, Download File Sizes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Event Week
- Measures - Upload File Sizes, Download File Sizes

## Notes

Migrated from TestRail C2462400. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
