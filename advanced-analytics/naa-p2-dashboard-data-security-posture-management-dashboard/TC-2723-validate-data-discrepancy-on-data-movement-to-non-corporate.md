---
schema_version: 1
id: TC-2723
title: Validate Data Discrepancy on Data Movement to Non-Corporate Instances (# of Events) widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Security Posture Management Dashboard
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
  - C2463772
  jira: []
---

## Objective

Validate Data Discrepancy on Data Movement to Non-Corporate Instances (# of Events) widget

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
| 2 | On the widget click the hamburger button | Measures - Application Events #Events |
| 3 | Click on Explore Data from here option | 2.Dimensions - Application Events Application , Application Events Application Instance ID , Application Events Activity |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Events
- 2.Dimensions - Application Events Application , Application Events Application Instance ID , Application Events Activity

## Notes

Migrated from TestRail C2463772. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Security Posture Management Dashboard.
