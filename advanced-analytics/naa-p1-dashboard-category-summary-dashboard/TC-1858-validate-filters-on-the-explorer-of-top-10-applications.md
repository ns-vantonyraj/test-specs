---
schema_version: 1
id: TC-1858
title: 'Validate Filters on the explorer of Top 10 Applications by # Sessions

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462107
  jira: []
---

## Objective

Validate Filters on the explorer of Top 10 Applications by # Sessions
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
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Page Events CCL |
| 3 | Page Events Traffic Type | Measures - Page Events #Users |
| 4 | Page Events Event Date | — |
| 5 | Pivot Ranks Pivot Rank Limit | — |
| 6 | Pivot Ranks Pivot Ranked Dimension | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events CCL
- Measures - Page Events #Users

## Notes

Migrated from TestRail C2462107. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
