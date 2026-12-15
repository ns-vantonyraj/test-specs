---
schema_version: 1
id: TC-2034
title: 'Validate Filters on explorer of Total Applications accessed this period

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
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
  - C2462341
  jira: []
---

## Objective

Validate Filters on explorer of Total Applications accessed this period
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
| 2 | Update the values on the filter: | Dimensions - Period Over Period Name |
| 3 | Page Events Event Date | Measures - Applications,Reference Period, Difference, Previous Period |
| 4 | Period Over Period Reference Date | — |
| 5 | Period Over Period Timeframe | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Name
- Measures - Applications,Reference Period, Difference, Previous Period

## Notes

Migrated from TestRail C2462341. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
