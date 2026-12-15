---
schema_version: 1
id: TC-2012
title: 'Validate filters on Top Users by Updated Events

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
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
  - C2462272
  jira: []
---

## Objective

Validate filters on Top Users by Updated Events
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
| 2 | Update the values on the filter: | Dimensions - User |
| 3 | Devices Event Date Required | Measures - Events, Devices |
| 4 | Devices Hostname | — |
| 5 | Devices User | — |
| 6 | Devices OS | — |
| 7 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Events, Devices

## Notes

Migrated from TestRail C2462272. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
