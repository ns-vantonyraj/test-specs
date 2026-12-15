---
schema_version: 1
id: TC-3299
title: Validate Filters on explorer of Errors by Type widget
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
  - C2464519
  jira: []
---

## Objective

Validate Filters on explorer of Errors by Type widget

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
| 2 | Update the values on the filter: | Dimensions - Error Type |
| 3 | Transaction Events Event Date | Measures - Transaction Events #Events |
| 4 | Transaction Events Application | — |
| 5 | Transaction Events Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Error Type
- Measures - Transaction Events #Events

## Notes

Migrated from TestRail C2464519. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Transaction SSL Errors - correct.
