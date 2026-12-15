---
schema_version: 1
id: TC-2686
title: Validate Filters on Allowed/Blocked Sites  widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463735
  jira: []
---

## Objective

Validate Filters on Allowed/Blocked Sites  widget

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
| 2 | Update the values on the filter: | Measures -Alerts #Alerts, Alerts #Sites , Page Events #Events ,Page Events #Sites |
| 3 | Page Events | Dimensions -Alerts Category |
| 4 | Alerts | — |

## Expected Results

- Widget data should show :
- Measures -Alerts #Alerts, Alerts #Sites , Page Events #Events ,Page Events #Sites
- Dimensions -Alerts Category

## Notes

Migrated from TestRail C2463735. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
