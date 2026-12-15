---
schema_version: 1
id: TC-1957
title: 'Validate Data Discrepancy on Top 10 Applications by # Sessions Widget'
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
  - C2462217
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Applications by # Sessions Widget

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
| 3 | Click on Explore Data from here option | Measures - Network Sessions |
| 4 | Validate data | Calculations - Application Destination, Sum - Total Network Sessions |

## Expected Results

- Widget data should show :
- Dimensions - Destination Host
- Measures - Network Sessions
- Calculations - Application Destination, Sum - Total Network Sessions

## Notes

Migrated from TestRail C2462217. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
