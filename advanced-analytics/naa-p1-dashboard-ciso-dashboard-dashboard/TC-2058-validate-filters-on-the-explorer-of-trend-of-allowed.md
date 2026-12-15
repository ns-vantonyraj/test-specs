---
schema_version: 1
id: TC-2058
title: 'Validate Filters on the explorer of Trend of Allowed/Blocked Traffic (past 90 days)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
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
  - C2462365
  jira: []
---

## Objective

Validate Filters on the explorer of Trend of Allowed/Blocked Traffic (past 90 days)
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
| 2 | Update the values on the filter: | Dimensions - Page Events Event Week |
| 3 | Page Events Events Week | Measures - Page Events Sum Total Bytes(GB), Alerts Sum Total Bytes(GB), Alerts Sum File Size (GB), Total Blocked Bytes (GB) |
| 4 | Alerts Event Week | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures - Page Events Sum Total Bytes(GB), Alerts Sum Total Bytes(GB), Alerts Sum File Size (GB), Total Blocked Bytes (GB)

## Notes

Migrated from TestRail C2462365. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
