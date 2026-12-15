---
schema_version: 1
id: TC-3296
title: 'Validate Data Discrepancy on # Errors Daily Count widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Web Transaction SSL Errors - correct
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
  - C2464516
  jira: []
---

## Objective

Validate Data Discrepancy on # Errors Daily Count widget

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
| 2 | On the widget click the hamburger button | Dimensions - Transaction Events Event Date |
| 3 | Click on Explore Data from here option | Measures - Client SSL Error, Server SSL Error |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Event Date
- Measures - Client SSL Error, Server SSL Error

## Notes

Migrated from TestRail C2464516. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Transaction SSL Errors - correct.
