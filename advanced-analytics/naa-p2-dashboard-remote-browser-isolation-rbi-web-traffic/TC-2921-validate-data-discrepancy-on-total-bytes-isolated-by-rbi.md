---
schema_version: 1
id: TC-2921
title: 'Validate Data Discrepancy on Total Bytes Isolated by RBI

  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Remote Browser Isolation (RBI) Web Traffic Dashboard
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
  - C2463970
  jira: []
---

## Objective

Validate Data Discrepancy on Total Bytes Isolated by RBI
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Measures -  Page Events Sum - Total Bytes(MB) |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Page Events Sum - Total Bytes(MB)

## Notes

Migrated from TestRail C2463970. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
