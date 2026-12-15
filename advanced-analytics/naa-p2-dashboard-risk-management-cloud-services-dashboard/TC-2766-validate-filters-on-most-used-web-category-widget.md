---
schema_version: 1
id: TC-2766
title: Validate Filters on Most Used Web Category widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463815
  jira: []
---

## Objective

Validate Filters on Most Used Web Category widget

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
| 2 | Update the values on the filter: | Measures -  Page Events #HTTP Transactions |
| 3 | Page Events Event Date | Dimensions -   Page Events Category |
| 4 | Page Events Category | — |

## Expected Results

- Widget data should show :
- Measures -  Page Events #HTTP Transactions
- Dimensions -   Page Events Category

## Notes

Migrated from TestRail C2463815. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
