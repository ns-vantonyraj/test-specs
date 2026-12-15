---
schema_version: 1
id: TC-2007
title: Validate Data Discrepancy on Devices by Current Version Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462267
  jira: []
---

## Objective

Validate Data Discrepancy on Devices by Current Version Widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions- Devices Current Client Version, Devices Client Supported Status |
| 3 | Click on Explore Data from here option | Measures - Devices, Hostname, Users |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions- Devices Current Client Version, Devices Client Supported Status
- Measures - Devices, Hostname, Users

## Notes

Migrated from TestRail C2462267. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
