---
schema_version: 1
id: TC-1949
title: Validate Data Discrepancy on Top Private Apps by Total Bytes widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462209
  jira: []
---

## Objective

Validate Data Discrepancy on Top Private Apps by Total Bytes widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Destination Host |
| 3 | Click on Explore Data from here option | Measures - Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Validate data | Calculations - Total Bytes, Total Bytes (MB) |

## Expected Results

- Widget data should show :
- Dimensions - Application, Destination Host
- Measures - Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Total Bytes, Total Bytes (MB)

## Notes

Migrated from TestRail C2462209. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
