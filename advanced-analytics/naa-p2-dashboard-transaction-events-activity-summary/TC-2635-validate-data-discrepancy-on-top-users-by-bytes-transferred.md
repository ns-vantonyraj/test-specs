---
schema_version: 1
id: TC-2635
title: Validate Data Discrepancy on Top Users by Bytes Transferred widget
product: Advanced Analytics
feature: NAA P2 Dashboard Transaction Events - Activity Summary Dashboard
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
  - C2463684
  jira: []
---

## Objective

Validate Data Discrepancy on Top Users by Bytes Transferred widget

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
| 2 | On the widget click the hamburger button | Measures - Transaction Events Sum-Total Bytes (GB) |
| 3 | Click on Explore Data from here option | Dimensions - Transaction Events User |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events Sum-Total Bytes (GB)
- Dimensions - Transaction Events User

## Notes

Migrated from TestRail C2463684. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events - Activity Summary Dashboard.
