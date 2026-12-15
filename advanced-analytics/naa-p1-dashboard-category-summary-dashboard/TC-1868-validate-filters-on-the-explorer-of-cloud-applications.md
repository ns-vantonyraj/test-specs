---
schema_version: 1
id: TC-1868
title: 'Validate Filters on the explorer of Cloud Applications by CCL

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
  - C2462117
  jira: []
---

## Objective

Validate Filters on the explorer of Cloud Applications by CCL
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
| 3 | Page Events Event Date | Measures - Page Events #Applications |
| 4 | Page Events Category | — |
| 5 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events CCL
- Measures - Page Events #Applications

## Notes

Migrated from TestRail C2462117. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
