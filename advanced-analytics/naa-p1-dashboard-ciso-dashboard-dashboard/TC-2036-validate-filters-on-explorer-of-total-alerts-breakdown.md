---
schema_version: 1
id: TC-2036
title: 'Validate Filters on explorer of Total Alerts Breakdown by Type (past 30 days)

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
  - C2462343
  jira: []
---

## Objective

Validate Filters on explorer of Total Alerts Breakdown by Type (past 30 days)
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
| 2 | Update the values on the filter: | Dimensions- Alert Type |
| 3 | Alerts Event Date | Measures - Alerts |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions- Alert Type
- Measures - Alerts

## Notes

Migrated from TestRail C2462343. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
