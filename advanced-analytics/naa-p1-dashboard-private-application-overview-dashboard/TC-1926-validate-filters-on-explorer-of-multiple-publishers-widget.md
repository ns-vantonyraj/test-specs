---
schema_version: 1
id: TC-1926
title: Validate Filters on explorer of Multiple Publishers Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462186
  jira: []
---

## Objective

Validate Filters on explorer of Multiple Publishers Widget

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
| 2 | Update the values on the filter: | Dimensions - Publisher Details |
| 3 | Network Events Event Date Required | Measures - Count of Pubs, List of Pubs |
| 4 | Network Events Publisher CN | — |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Publisher Details
- Measures - Count of Pubs, List of Pubs

## Notes

Migrated from TestRail C2462186. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
