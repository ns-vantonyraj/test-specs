---
schema_version: 1
id: TC-1846
title: 'Validate Filters on the explorer of Top Application by # Users

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462095
  jira: []
---

## Objective

Validate Filters on the explorer of Top Application by # Users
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
| 2 | Update the values on the filter: | Dimensions - Page Events Application |
| 3 | Page Events Event Date | Measures - Page Events #Users |
| 4 | Page Events Traffic Type | — |
| 5 | Page Events Category | — |
| 6 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application
- Measures - Page Events #Users

## Notes

Migrated from TestRail C2462095. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
