---
schema_version: 1
id: TC-2008
title: Validate Filters on Devices by Current Version Widget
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
  - C2462268
  jira: []
---

## Objective

Validate Filters on Devices by Current Version Widget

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
| 2 | Update the values on the filter: | Dimensions- Devices Current Client Version, Devices Client Supported Status |
| 3 | Devices Event Date Required | Measures - Devices, Hostname, Users |
| 4 | Devices Hostname | — |
| 5 | Devices User | — |
| 6 | Devices OS | — |
| 7 | Devices User Group | — |
| 8 | Devices Current Client Status Update Reason | — |

## Expected Results

- Widget data should show :
- Dimensions- Devices Current Client Version, Devices Client Supported Status
- Measures - Devices, Hostname, Users

## Notes

Migrated from TestRail C2462268. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
