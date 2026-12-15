---
schema_version: 1
id: TC-1728
title: Validate Data Discrepancy on  Risky Application & Traffic Details  widget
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
  - C2457921
  jira: []
---

## Objective

Validate Data Discrepancy on  Risky Application & Traffic Details  widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Category, Application Events Applications, Application Events Applications Instance ID, Application Events Instance Tags, Application Events Activity, Application Events User,Application Events Sanctioned (Yes/No), Application Events CCl |
| 3 | Click on Explore Data from here option | Measures - Application Event Sum - File Size |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Category, Application Events Applications, Application Events Applications Instance ID, Application Events Instance Tags, Application Events Activity, Application Events User,Application Events Sanctioned (Yes/No), Application Events CCl
- Measures - Application Event Sum - File Size

## Notes

Migrated from TestRail C2457921. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
