---
schema_version: 1
id: TC-2472
title: Validate Filters on Trend of Uploads Over Time by CCL Widget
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
  - C2462898
  jira: []
---

## Objective

Validate Filters on Trend of Uploads Over Time by CCL Widget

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
| 2 | Update the values on the filter: | Dimensions - Event Date, CCL |
| 3 | Page Events Event Date Required | Measures - Sum Bytes Uploaded (MB) |
| 4 | Page Events CCL | — |
| 5 | Page Events Access Method | — |
| 6 | Page Events Sanctioned (Yes / No) | — |
| 7 | Page Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Date, CCL
- Measures - Sum Bytes Uploaded (MB)

## Notes

Migrated from TestRail C2462898. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
