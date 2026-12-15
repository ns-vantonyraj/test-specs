---
schema_version: 1
id: TC-3206
title: Validate Data Discrepancy on User Stitching widget
product: Advanced Analytics
feature: NAA P1 Dashboard User Investigation Dashboard - correct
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
  - C2464426
  jira: []
---

## Objective

Validate Data Discrepancy on User Stitching widget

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
| 2 | On the widget click the hamburger button | Dimensions  - Events User, Application Events from User, Application Events Application, Application Events Application Instance ID, Application Events Activity, Application Events Action |
| 3 | Click on Explore Data from here option | 2.Measures -  Application Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions  - Events User, Application Events from User, Application Events Application, Application Events Application Instance ID, Application Events Activity, Application Events Action
- 2.Measures -  Application Events #Events

## Notes

Migrated from TestRail C2464426. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Investigation Dashboard - correct.
