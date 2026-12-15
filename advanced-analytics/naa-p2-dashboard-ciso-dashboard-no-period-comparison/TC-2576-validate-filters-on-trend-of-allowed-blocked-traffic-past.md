---
schema_version: 1
id: TC-2576
title: 'Validate Filters on Trend of Allowed/Blocked Traffic (past 90 days)

  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463625
  jira: []
---

## Objective

Validate Filters on Trend of Allowed/Blocked Traffic (past 90 days)
widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Page Events Event Week |
| 3 | Page Events | Dimensions- Page Events Sum - Total Bytes (GB) ,Alerts Sum -  Total Bytes (GB) ,Alerts Sum - File Size (GB) , Total Blocked Bytes (GB) |
| 4 | Alerts | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Event Week
- Dimensions- Page Events Sum - Total Bytes (GB) ,Alerts Sum -  Total Bytes (GB) ,Alerts Sum - File Size (GB) , Total Blocked Bytes (GB)

## Notes

Migrated from TestRail C2463625. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
