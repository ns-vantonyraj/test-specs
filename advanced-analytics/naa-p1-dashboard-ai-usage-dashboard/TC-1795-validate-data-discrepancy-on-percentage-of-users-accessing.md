---
schema_version: 1
id: TC-1795
title: Validate Data Discrepancy on Percentage of Users Accessing AI Apps
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2461977
  jira: []
---

## Objective

Validate Data Discrepancy on Percentage of Users Accessing AI Apps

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
| 2 | On the widget click the hamburger button | Dimensions - Percentage of users accessing AI apps |
| 3 | Click on Explore Data from here option | Measures - Users,AI Users |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Percentage of users accessing AI apps
- Measures - Users,AI Users

## Notes

Migrated from TestRail C2461977. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
