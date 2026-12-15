---
schema_version: 1
id: TC-1726
title: Validate Data Discrepancy onTop 10 Risky Applications & Traffic (Application | Instance | User
  | From User | Activity | Action) widget
product: Advanced Analytics
feature: NAA P2 Dashboard Application Category Dashboard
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
  - C2457919
  jira: []
---

## Objective

Validate Data Discrepancy onTop 10 Risky Applications & Traffic (Application | Instance | User | From User | Activity | Action) widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Applications, Application Events Applications Instance, Application Events User, Application Events Activity, Application Events Action |
| 3 | Click on Explore Data from here option | Measures - Application Event Sum - File Size |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Applications, Application Events Applications Instance, Application Events User, Application Events Activity, Application Events Action
- Measures - Application Event Sum - File Size

## Notes

Migrated from TestRail C2457919. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
