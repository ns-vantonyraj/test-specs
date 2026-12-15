---
schema_version: 1
id: TC-1948
title: Validate filters on Data Centers widget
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
  - C2462208
  jira: []
---

## Objective

Validate filters on Data Centers widget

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
| 2 | Update the values on the filter: | Measures - Count of Netskope Host POP |
| 3 | Network Events Event Date Required | — |
| 4 | Network Events Publisher CN | — |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Measures - Count of Netskope Host POP

## Notes

Migrated from TestRail C2462208. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
