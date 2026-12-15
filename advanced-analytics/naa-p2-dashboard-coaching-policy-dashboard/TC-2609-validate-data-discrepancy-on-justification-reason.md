---
schema_version: 1
id: TC-2609
title: Validate Data Discrepancy on Justification Reason Information for Proceed users widget
product: Advanced Analytics
feature: NAA P2 Dashboard Coaching Policy Dashboard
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
  - C2463658
  jira: []
---

## Objective

Validate Data Discrepancy on Justification Reason Information for Proceed users widget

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
| 2 | On the widget click the hamburger button | Measures- Alerts #Users, Alerts #Alerts,Alerts #Objects |
| 3 | Click on Explore Data from here option | Dimensions- Alerts Justification Type, Alerts Justification Reason |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures- Alerts #Users, Alerts #Alerts,Alerts #Objects
- Dimensions- Alerts Justification Type, Alerts Justification Reason

## Notes

Migrated from TestRail C2463658. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Coaching Policy Dashboard.
