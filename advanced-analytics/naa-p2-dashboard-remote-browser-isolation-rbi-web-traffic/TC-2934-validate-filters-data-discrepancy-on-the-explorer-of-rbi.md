---
schema_version: 1
id: TC-2934
title: Validate Filters Data Discrepancy  on the explorer of RBI Web Traffic Details widget
product: Advanced Analytics
feature: NAA P2 Dashboard Remote Browser Isolation (RBI) Web Traffic Dashboard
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
  - C2463983
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of RBI Web Traffic Details widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events User, Page Events Site, Page Events URL, Page Events Category |
| 3 | Page Events Event Date | Measures -  Page Events Sum - Total Bytes |
| 4 | Page Events Action | — |
| 5 | Page Events Traffic Type | — |
| 6 | Page Events Bypass Traffic (Yes / No) | — |
| 7 | Page Events User | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Site, Page Events URL, Page Events Category
- Measures -  Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463983. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
