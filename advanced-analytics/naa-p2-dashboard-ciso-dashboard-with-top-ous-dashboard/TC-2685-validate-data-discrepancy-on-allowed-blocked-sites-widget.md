---
schema_version: 1
id: TC-2685
title: Validate Data Discrepancy on Allowed/Blocked Sites widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463734
  jira: []
---

## Objective

Validate Data Discrepancy on Allowed/Blocked Sites widget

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
| 2 | On the widget click the hamburger button | Measures -Alerts #Alerts, Alerts #Sites , Page Events #Events ,Page Events #Sites |
| 3 | Click on Explore Data from here option | Dimensions -Alerts Category |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -Alerts #Alerts, Alerts #Sites , Page Events #Events ,Page Events #Sites
- Dimensions -Alerts Category

## Notes

Migrated from TestRail C2463734. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
