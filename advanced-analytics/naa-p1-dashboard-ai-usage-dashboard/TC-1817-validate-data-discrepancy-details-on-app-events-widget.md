---
schema_version: 1
id: TC-1817
title: "Validate Data Discrepancy Details on App Events\r\nwidget"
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
  - C2461999
  jira: []
---

## Objective

Validate Data Discrepancy Details on App Events
widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application, Instacne ID, Instance Name, Instance Tags, Category, Alets(Yes,No), Policy Name, Action, Activity |
| 3 | Click on Explore Data from here option | Measures - Events, Users |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Instacne ID, Instance Name, Instance Tags, Category, Alets(Yes,No), Policy Name, Action, Activity
- Measures - Events, Users

## Notes

Migrated from TestRail C2461999. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
