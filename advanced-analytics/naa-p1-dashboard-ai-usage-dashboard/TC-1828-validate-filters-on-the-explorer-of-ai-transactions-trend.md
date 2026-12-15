---
schema_version: 1
id: TC-1828
title: 'Validate Filters on the explorer of AI Transactions Trend (Transactions Data)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462010
  jira: []
---

## Objective

Validate Filters on the explorer of AI Transactions Trend (Transactions Data)
widget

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
| 2 | Update the values on the filter: | Dimensions - Transaction Events Event Date |
| 3 | Transaction Events Event Date | Measures - Transaction Events Events |
| 4 | Transaction Events Application | — |
| 5 | Transaction Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Transaction Events Event Date
- Measures - Transaction Events Events

## Notes

Migrated from TestRail C2462010. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
