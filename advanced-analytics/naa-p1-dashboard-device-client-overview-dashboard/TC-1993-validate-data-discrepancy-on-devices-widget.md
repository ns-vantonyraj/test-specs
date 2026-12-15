---
schema_version: 1
id: TC-1993
title: Validate Data Discrepancy on Devices Widget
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
  - C2462253
  jira: []
---

## Objective

Validate Data Discrepancy on Devices Widget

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
| 2 | On the widget click the hamburger button | . Measures - Devices |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- . Measures - Devices

## Notes

Migrated from TestRail C2462253. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
