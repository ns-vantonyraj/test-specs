---
schema_version: 1
id: TC-3302
title: Validate Data Discrepancy on Errors by Type Details widget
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
  - C2464522
  jira: []
---

## Objective

Validate Data Discrepancy on Errors by Type Details widget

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
| 2 | On the widget click the hamburger button | Dimensions - Transaction Events Client SSL Error |
| 3 | Click on Explore Data from here option | Measures -  Transaction Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Client SSL Error
- Measures -  Transaction Events #Events

## Notes

Migrated from TestRail C2464522. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Transaction SSL Errors - correct.
