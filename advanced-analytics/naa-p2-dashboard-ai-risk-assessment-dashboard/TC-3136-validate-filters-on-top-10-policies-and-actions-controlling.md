---
schema_version: 1
id: TC-3136
title: Validate Filters on Top 10 Policies and Actions Controlling AI Usage widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464186
  jira: []
---

## Objective

Validate Filters on Top 10 Policies and Actions Controlling AI Usage widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Policy Name, Application Events Applications, Updated Policy Name, Application Events Activity, Application Events Action |
| 3 | Application Events Event Date | Measures - Application Events #Events |
| 4 | Application Events Other Category | — |
| 5 | Application Events Application | — |
| 6 | Application Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Policy Name, Application Events Applications, Updated Policy Name, Application Events Activity, Application Events Action
- Measures - Application Events #Events

## Notes

Migrated from TestRail C2464186. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
