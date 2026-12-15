---
schema_version: 1
id: TC-1929
title: Validate Data Discrepancy on Private Access Publisher Usage by Bytes Widget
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
  - C2462189
  jira: []
---

## Objective

Validate Data Discrepancy on Private Access Publisher Usage by Bytes Widget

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
| 2 | On the widget click the hamburger button | Dimensions - User, Publisher CN, Policy Name, Destination Host |
| 3 | Click on Explore Data from here option | Measures - Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Validate data | Calculations - Total Bytes |

## Expected Results

- Widget data should show :
- Dimensions - User, Publisher CN, Policy Name, Destination Host
- Measures - Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Total Bytes

## Notes

Migrated from TestRail C2462189. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
