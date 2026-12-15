---
schema_version: 1
id: TC-1946
title: Validate Filters on Sessions Widget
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
  - C2462206
  jira: []
---

## Objective

Validate Filters on Sessions Widget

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
| 2 | Update the values on the filter: | Measures - Network Sessions |
| 3 | Network Events Event Date Required | — |
| 4 | Network Events Publisher CN | — |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Measures - Network Sessions

## Notes

Migrated from TestRail C2462206. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
