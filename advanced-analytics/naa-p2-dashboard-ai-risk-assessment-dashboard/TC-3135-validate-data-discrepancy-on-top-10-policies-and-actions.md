---
schema_version: 1
id: TC-3135
title: Validate Data Discrepancy on Top 10 Policies and Actions Controlling AI Usage widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464185
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Policies and Actions Controlling AI Usage widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Policy Name, Application Events Applications, Updated Policy Name, Application Events Activity, Application Events Action |
| 3 | Click on Explore Data from here option | Measures - Application Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Policy Name, Application Events Applications, Updated Policy Name, Application Events Activity, Application Events Action
- Measures - Application Events #Events

## Notes

Migrated from TestRail C2464185. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
