---
schema_version: 1
id: TC-2657
title: Validate Data Discrepancy on DLP Alerts this period widget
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
  - C2463706
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Alerts this period widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts #Alerts , Reference Period , Difference ,Previous Period |
| 3 | Click on Explore Data from here option | Dimensions - Period Over Period Period Name |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts , Reference Period , Difference ,Previous Period
- Dimensions - Period Over Period Period Name

## Notes

Migrated from TestRail C2463706. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
