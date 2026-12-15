---
schema_version: 1
id: TC-2818
title: Validate filters on Total malicious URLs detected this period widget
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
  - C2463867
  jira: []
---

## Objective

Validate filters on Total malicious URLs detected this period widget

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
| 3 | Alerts Event Date | Measures - #URL, Difference, Reference Period, Previous Period |
| 4 | Period Over Period Reference Period | — |
| 5 | Period Over Period Timeframe | — |
| 6 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - #URL, Difference, Reference Period, Previous Period

## Notes

Migrated from TestRail C2463867. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
