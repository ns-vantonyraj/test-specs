---
schema_version: 1
id: TC-2533
title: Validate Data Discrepancy on Application Activities widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463582
  jira: []
---

## Objective

Validate Data Discrepancy on Application Activities widget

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
| 2 | On the widget click the hamburger button | Dimensions - Application Events Event Timestamp, Application Events Application, Application Events Category, Application Events User |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Event Timestamp, Application Events Application, Application Events Category, Application Events User

## Notes

Migrated from TestRail C2463582. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
