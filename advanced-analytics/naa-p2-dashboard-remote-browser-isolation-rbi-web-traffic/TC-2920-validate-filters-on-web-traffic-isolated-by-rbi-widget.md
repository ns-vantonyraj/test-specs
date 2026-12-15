---
schema_version: 1
id: TC-2920
title: 'Validate Filters on # Web Traffic Isolated by RBI widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Remote Browser Isolation (RBI) Web Traffic Dashboard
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
  - C2463969
  jira: []
---

## Objective

Validate Filters on # Web Traffic Isolated by RBI widget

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
| 2 | Update the values on the filter: | Measures -  Page Events #Events |
| 3 | Page Events Event Date | — |
| 4 | Page Events Action | — |
| 5 | Page Events Traffic Type | — |
| 6 | Page Events Bypass Traffic (Yes / No) | — |

## Expected Results

- Widget data should show :
- Measures -  Page Events #Events

## Notes

Migrated from TestRail C2463969. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
