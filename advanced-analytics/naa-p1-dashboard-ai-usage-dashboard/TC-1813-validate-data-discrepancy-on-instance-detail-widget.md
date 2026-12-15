---
schema_version: 1
id: TC-1813
title: Validate Data Discrepancy on Instance Detail widget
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
  - C2461995
  jira: []
---

## Objective

Validate Data Discrepancy on Instance Detail widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Instance ID |
| 3 | Click on Explore Data from here option | Measures - Users, Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Instance ID
- Measures - Users, Events

## Notes

Migrated from TestRail C2461995. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
