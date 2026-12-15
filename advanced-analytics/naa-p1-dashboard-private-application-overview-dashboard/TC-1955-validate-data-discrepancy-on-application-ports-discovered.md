---
schema_version: 1
id: TC-1955
title: Validate Data Discrepancy on Application Ports Discovered widget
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
  - C2462215
  jira: []
---

## Objective

Validate Data Discrepancy on Application Ports Discovered widget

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
| 2 | On the widget click the hamburger button | Dimensions - Policy Name, Destination Host, IP Protocol, Port Number |
| 3 | Click on Explore Data from here option | Measures - Sum of Total Bytes |
| 4 | Validate data | Calculations - Total Traffic (GB) |

## Expected Results

- Widget data should show :
- Dimensions - Policy Name, Destination Host, IP Protocol, Port Number
- Measures - Sum of Total Bytes
- Calculations - Total Traffic (GB)

## Notes

Migrated from TestRail C2462215. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
