---
schema_version: 1
id: TC-2822
title: Validate Filters Data Discrepancy  on Total URLs blocked this period widget
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463871
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on Total URLs blocked this period widget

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
| 2 | Update the values on the filter: | Dimensions - Period Over Period Period Name |
| 3 | Alerts Event Date | Measures - #URL |
| 4 | Period Over Period Reference Period | Calculations- Difference, Reference Period, Previous Period |
| 5 | Period Over Period Timeframe | — |
| 6 | Alerts Action | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - #URL
- Calculations- Difference, Reference Period, Previous Period

## Notes

Migrated from TestRail C2463871. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
