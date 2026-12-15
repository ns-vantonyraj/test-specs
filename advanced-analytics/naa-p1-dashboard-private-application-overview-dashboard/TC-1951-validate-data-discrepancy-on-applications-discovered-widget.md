---
schema_version: 1
id: TC-1951
title: Validate Data Discrepancy on Applications Discovered Widget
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
  - C2462211
  jira: []
---

## Objective

Validate Data Discrepancy on Applications Discovered Widget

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
| 2 | On the widget click the hamburger button | Dimensions - Destination Host |
| 3 | Click on Explore Data from here option | Measures - Count of Policy Name, Sum Bytes Downloaded, Sum Bytes Uploaded |
| 4 | Validate data | Calculations - Total Downloaded, Total Uploaded |

## Expected Results

- Widget data should show :
- Dimensions - Destination Host
- Measures - Count of Policy Name, Sum Bytes Downloaded, Sum Bytes Uploaded
- Calculations - Total Downloaded, Total Uploaded

## Notes

Migrated from TestRail C2462211. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
