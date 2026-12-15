---
schema_version: 1
id: TC-3279
title: Validate Filters on Trend of Total Bandwidth Consumption - Top Users widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Firewall Discovery Dashboard - correct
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
  - C2464499
  jira: []
---

## Objective

Validate Filters on Trend of Total Bandwidth Consumption - Top Users widget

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
| 2 | Update the values on the filter: | Dimensions - Cloud Firewall Events Event Date |
| 3 | Cloud Firewall Events Event Date | Measures - Cloud Firewall Events Sum - Total Bytes(GB) |
| 4 | Cloud Firewall Events Traffic Type | — |
| 5 | Pivot Ranks Pivot Ranked Dimension | — |
| 6 | Pivot Ranks Pivot Ranked Measure | — |
| 7 | Cloud Firewall Events User Group | — |

## Expected Results

- Widget data should show :
- Dimensions - Cloud Firewall Events Event Date
- Measures - Cloud Firewall Events Sum - Total Bytes(GB)

## Notes

Migrated from TestRail C2464499. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
