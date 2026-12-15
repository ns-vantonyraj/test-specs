---
schema_version: 1
id: TC-3301
title: Validate Filters on explorer of  Users Encountering Client SSL Errors widget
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
  - C2464521
  jira: []
---

## Objective

Validate Filters on explorer of  Users Encountering Client SSL Errors widget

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
| 2 | Update the values on the filter: | Measures - Transaction Events #Users |
| 3 | Transaction Events Event Date | — |
| 4 | Transaction Events Client SSL Error | — |
| 5 | Transaction Events Application | — |
| 6 | Transaction Events Category | — |

## Expected Results

- Widget data should show :
- Measures - Transaction Events #Users

## Notes

Migrated from TestRail C2464521. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Transaction SSL Errors - correct.
