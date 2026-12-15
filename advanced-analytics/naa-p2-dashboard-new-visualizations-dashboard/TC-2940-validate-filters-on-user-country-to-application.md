---
schema_version: 1
id: TC-2940
title: Validate Filters on  User Country to Application to Destination Country widget
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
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
  - C2463989
  jira: []
---

## Objective

Validate Filters on  User Country to Application to Destination Country widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Page Events Source Country,Page Events Application,Page Events Destination Country |
| 3 | Page Events Source Country | Measures - Page Events Sum - Total Bytes |
| 4 | Page Events Destination Country | — |
| 5 | Page Events Application | — |
| 6 | Page Events Event Date | — |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Source Country,Page Events Application,Page Events Destination Country
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463989. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
