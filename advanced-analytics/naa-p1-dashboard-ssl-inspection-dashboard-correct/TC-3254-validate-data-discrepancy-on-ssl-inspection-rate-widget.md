---
schema_version: 1
id: TC-3254
title: Validate Data Discrepancy on SSL Inspection Rate widget
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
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
  - C2464474
  jira: []
---

## Objective

Validate Data Discrepancy on SSL Inspection Rate widget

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
| 2 | On the widget click the hamburger button | Measures - Sum - Bypassed Traffic - Total Bytes(GB), Sum - Inspected Traffic - Total Bytes(GB) |
| 3 | Click on Explore Data from here option | Calculations- SSL Inspection - Total Bytes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Sum - Bypassed Traffic - Total Bytes(GB), Sum - Inspected Traffic - Total Bytes(GB)
- Calculations- SSL Inspection - Total Bytes

## Notes

Migrated from TestRail C2464474. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
