---
schema_version: 1
id: TC-1928
title: Validate Filters on Netskope DataCenters Widget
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
  - C2462188
  jira: []
---

## Objective

Validate Filters on Netskope DataCenters Widget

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
| 2 | Update the values on the filter: | Dimensions - Netskope Host POP, Netskope Host POP General |
| 3 | Network Events Event Date Required | Measures - Netskope Locations |
| 4 | Network Events Publisher CN | — |
| 5 | Network Events Destination Host | — |
| 6 | Network Events User | — |
| 7 | Network Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Netskope Host POP, Netskope Host POP General
- Measures - Netskope Locations

## Notes

Migrated from TestRail C2462188. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
