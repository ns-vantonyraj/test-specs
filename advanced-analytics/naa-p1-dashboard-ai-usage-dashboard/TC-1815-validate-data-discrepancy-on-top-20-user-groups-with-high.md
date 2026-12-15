---
schema_version: 1
id: TC-1815
title: "Validate Data Discrepancy on Top 20 User Groups with High AI Usage\r\nwidget"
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
  - C2461997
  jira: []
---

## Objective

Validate Data Discrepancy on Top 20 User Groups with High AI Usage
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
| 2 | On the widget click the hamburger button | Dimensions - User Group |
| 3 | Click on Explore Data from here option | Calculations - percentage of Users accessing AI apps |
| 4 | Validate data | Measures - Users, AI Users, |

## Expected Results

- Widget data should show :
- Dimensions - User Group
- Calculations - percentage of Users accessing AI apps
- Measures - Users, AI Users,

## Notes

Migrated from TestRail C2461997. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
