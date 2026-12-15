---
schema_version: 1
id: TC-2060
title: 'Validate Filters on the explorer of Allowed/Blocked Sites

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
  - C2462367
  jira: []
---

## Objective

Validate Filters on the explorer of Allowed/Blocked Sites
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
| 2 | Update the values on the filter: | Dimensions - Alerts Category |
| 3 | Alerts Category | Measures - Alerts Alerts , Alerts Sites Page Events Events, Page Events Sites |
| 4 | Page Events Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Category
- Measures - Alerts Alerts , Alerts Sites Page Events Events, Page Events Sites

## Notes

Migrated from TestRail C2462367. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
