---
schema_version: 1
id: TC-2016
title: 'Validate Filter on Overall Devices Status &amp; Change Reasons (#Events)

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
  - C2462276
  jira: []
---

## Objective

Validate Filter on Overall Devices Status &amp; Change Reasons (#Events)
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
| 2 | Update the values on the filter: | Dimensions-  Client Status - Historical Data, Client Status Update Reasons - Historical Data |
| 3 | Devices Event Date Required | Measures - Events |
| 4 | Devices Device ID | — |
| 5 | Devices Client Status | — |
| 6 | Devices Client Status Update Reason | — |
| 7 | Devices Hostname | — |
| 8 | Devices User | — |
| 9 | Devices OS | — |
| 10 | Devices User Group | — |
| 11 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions-  Client Status - Historical Data, Client Status Update Reasons - Historical Data
- Measures - Events

## Notes

Migrated from TestRail C2462276. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
