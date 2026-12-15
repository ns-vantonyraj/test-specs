---
schema_version: 1
id: TC-1954
title: Validate Filter Data Discrepancy on Trend of Application Upload/Download widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462214
  jira: []
---

## Objective

Validate Filter Data Discrepancy on Trend of Application Upload/Download widget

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
| 2 | Update the values on the filter: | Dimensions - Event Month |
| 3 | Network Events Event Date Required | Measures - Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Network Events Publisher CN | Calculations - Downloaded (GB), Uploaded (GB) |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Month
- Measures - Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Downloaded (GB), Uploaded (GB)

## Notes

Migrated from TestRail C2462214. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
