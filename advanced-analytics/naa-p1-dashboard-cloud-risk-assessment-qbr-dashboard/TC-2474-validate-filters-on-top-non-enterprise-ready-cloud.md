---
schema_version: 1
id: TC-2474
title: Validate Filters on Top Non Enterprise-Ready Cloud Categories by Uploads  Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462900
  jira: []
---

## Objective

Validate Filters on Top Non Enterprise-Ready Cloud Categories by Uploads  Widget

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
| 2 | Update the values on the filter: | Dimensions - Category, CCL, Pivot Rank |
| 3 | Page Events Event Date Required | Measures - Sum Total Bytes |
| 4 | Page Events CCL | — |
| 5 | Page Events Access Method | — |
| 6 | Page Events Sanctioned (Yes / No) | — |
| 7 | Page Events Traffic Type | — |
| 8 | Pivot Ranks Pivot Rank Limit | — |
| 9 | Pivot Ranks Pivot Ranked Dimension | — |
| 10 | Pivot Ranks Pivot Ranked Measure | — |

## Expected Results

- Widget data should show :
- Dimensions - Category, CCL, Pivot Rank
- Measures - Sum Total Bytes

## Notes

Migrated from TestRail C2462900. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
