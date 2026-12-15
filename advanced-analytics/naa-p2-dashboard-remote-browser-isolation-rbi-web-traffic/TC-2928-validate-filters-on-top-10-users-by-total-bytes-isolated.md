---
schema_version: 1
id: TC-2928
title: Validate Filters on Top 10 Users by Total Bytes Isolated widget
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
  - C2463977
  jira: []
---

## Objective

Validate Filters on Top 10 Users by Total Bytes Isolated widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Events Users |
| 3 | Page Events Event Date | Measures -  Page Events Sum - Total Bytes |
| 4 | Page Events Action | — |
| 5 | Page Events Traffic Type | — |
| 6 | Page Events Bypass Traffic (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Events Users
- Measures -  Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463977. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
