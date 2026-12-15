---
schema_version: 1
id: TC-3303
title: Validate Filters on Errors by Type Details widget
product: Advanced Analytics
feature: NAA P1 Dashboard Web Transaction SSL Errors - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464523
  jira: []
---

## Objective

Validate Filters on Errors by Type Details widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Transaction Events Client SSL Error |
| 3 | Transaction Events Event Date | Measures -  Transaction Events #Events |
| 4 | Transaction Events Client SSL Error | — |
| 5 | Transaction Events Application | — |
| 6 | Transaction Events Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Client SSL Error
- Measures -  Transaction Events #Events

## Notes

Migrated from TestRail C2464523. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Transaction SSL Errors - correct.
