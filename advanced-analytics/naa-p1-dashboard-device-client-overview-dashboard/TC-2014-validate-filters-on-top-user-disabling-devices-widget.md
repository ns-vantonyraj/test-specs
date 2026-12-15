---
schema_version: 1
id: TC-2014
title: 'Validate Filters on Top User Disabling Devices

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
  - C2462274
  jira: []
---

## Objective

Validate Filters on Top User Disabling Devices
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
| 4 | Devices Client Status Update Reason | — |
| 5 | Devices Hostname | — |
| 6 | Devices User | — |
| 7 | Devices OS | — |
| 8 | Devices User Group | — |
| 9 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Events, Devices

## Notes

Migrated from TestRail C2462274. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
