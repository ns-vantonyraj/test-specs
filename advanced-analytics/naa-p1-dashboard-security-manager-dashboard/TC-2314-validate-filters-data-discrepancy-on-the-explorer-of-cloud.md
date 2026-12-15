---
schema_version: 1
id: TC-2314
title: 'Validate Filters Data Discrepancy on the explorer of Cloud Apps vs. All Web Traffic

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Manager-Dashboard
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
  - C2462739
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Cloud Apps vs. All Web Traffic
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
| 2 | Update the values on the filter: | Dimensions: Type of Traffic |
| 3 | Page Events Event Date | Measures - Page Events #HTTP Transactions |
| 4 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions: Type of Traffic
- Measures - Page Events #HTTP Transactions

## Notes

Migrated from TestRail C2462739. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
