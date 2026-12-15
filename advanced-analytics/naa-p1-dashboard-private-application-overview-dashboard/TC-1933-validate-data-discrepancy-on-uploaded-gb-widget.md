---
schema_version: 1
id: TC-1933
title: Validate Data Discrepancy on Uploaded (GB) Widget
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
  - C2462193
  jira: []
---

## Objective

Validate Data Discrepancy on Uploaded (GB) Widget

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
| 2 | On the widget click the hamburger button | Dimensions- Bytes Uploaded |
| 3 | Click on Explore Data from here option | Measures - Sum of Bytes Uploaded |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions- Bytes Uploaded
- Measures - Sum of Bytes Uploaded

## Notes

Migrated from TestRail C2462193. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
