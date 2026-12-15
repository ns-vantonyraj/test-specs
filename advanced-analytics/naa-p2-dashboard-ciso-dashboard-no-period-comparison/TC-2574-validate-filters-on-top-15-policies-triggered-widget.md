---
schema_version: 1
id: TC-2574
title: 'Validate Filters on Top 15 Policies Triggered

  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463623
  jira: []
---

## Objective

Validate Filters on Top 15 Policies Triggered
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
| 1 | — | Widget data should show : |
| 2 | — | Measures - Alerts #Alerts |
| 3 | — | Dimensions- Alerts Action , Alerts Policy Name |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions- Alerts Action , Alerts Policy Name

## Notes

Migrated from TestRail C2463623. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
