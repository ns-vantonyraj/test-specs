---
schema_version: 1
id: TC-1959
title: 'Validate Data Discrepancy on Top 10 Users by # Sessions widget'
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
  - C2462219
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Users by # Sessions widget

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
| 2 | On the widget click the hamburger button | Dimensions - User |
| 3 | Click on Explore Data from here option | Measures - Network Sessions |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Network Sessions

## Notes

Migrated from TestRail C2462219. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
