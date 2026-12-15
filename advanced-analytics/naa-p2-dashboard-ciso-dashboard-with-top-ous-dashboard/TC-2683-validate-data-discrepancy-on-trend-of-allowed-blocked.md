---
schema_version: 1
id: TC-2683
title: Validate Data Discrepancy on Trend of Allowed/Blocked Traffic (past 90 days) widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463732
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of Allowed/Blocked Traffic (past 90 days) widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events Sum-Total Bytes (GB) , Alerts Sum- Total Bytes (GB) ,Alerts Sum- File Size(GB) , Total Blocked Bytes (GB) |
| 3 | Click on Explore Data from here option | Dimensions - Page Events Event Week |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum-Total Bytes (GB) , Alerts Sum- Total Bytes (GB) ,Alerts Sum- File Size(GB) , Total Blocked Bytes (GB)
- Dimensions - Page Events Event Week

## Notes

Migrated from TestRail C2463732. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
