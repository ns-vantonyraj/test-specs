---
schema_version: 1
id: TC-2925
title: Validate Data Discrepancy on% Web Traffic Isolated by RBI widget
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
  - C2463974
  jira: []
---

## Objective

Validate Data Discrepancy on% Web Traffic Isolated by RBI widget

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
| 2 | On the widget click the hamburger button | Measures -  Isolated Traffic, Page Events #Events, % of Total - Isolated Traffic |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Isolated Traffic, Page Events #Events, % of Total - Isolated Traffic

## Notes

Migrated from TestRail C2463974. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
