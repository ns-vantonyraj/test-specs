---
schema_version: 1
id: TC-2480
title: Validate Filters on Top Unmanaged/Unsanctioned Apps Breakdown by Activity, Risk, and Policy Action
  Widget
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
  - C2462906
  jira: []
---

## Objective

Validate Filters on Top Unmanaged/Unsanctioned Apps Breakdown by Activity, Risk, and Policy Action Widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Activity, Activity Risk, Policy Action |
| 3 | Application Events Event Date Required | Measures - Events |
| 4 | Custom Fields Activity Risk | — |
| 5 | Ápplication Events Sanctioned (Yes / No) | — |
| 6 | Ápplication Events Application | — |
| 7 | Ápplication Events Category | — |
| 8 | Ápplication Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Activity, Activity Risk, Policy Action
- Measures - Events

## Notes

Migrated from TestRail C2462906. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
