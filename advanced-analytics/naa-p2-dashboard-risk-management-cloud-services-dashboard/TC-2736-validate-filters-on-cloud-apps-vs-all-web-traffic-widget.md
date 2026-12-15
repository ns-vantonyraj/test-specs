---
schema_version: 1
id: TC-2736
title: Validate Filters on Cloud Apps vs. All Web Traffic widget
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
  - C2463785
  jira: []
---

## Objective

Validate Filters on Cloud Apps vs. All Web Traffic widget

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
| 2 | Update the values on the filter: | Measures - Page Events #HTTP Transactions |
| 3 | Page Events Event Date | Dimensions - Type of Traffic |
| 4 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #HTTP Transactions
- Dimensions - Type of Traffic

## Notes

Migrated from TestRail C2463785. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
