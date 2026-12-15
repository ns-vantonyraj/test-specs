---
schema_version: 1
id: TC-2656
title: Validate Filters on Trend of Alerts for Top 5 Organization Units (past 90 days)  widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463705
  jira: []
---

## Objective

Validate Filters on Trend of Alerts for Top 5 Organization Units (past 90 days)  widget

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
| 3 | — | Dimensions - Alerts Organization Unit, Pivot Ranks Pivot Rank , Alerts Event Week |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions - Alerts Organization Unit, Pivot Ranks Pivot Rank , Alerts Event Week

## Notes

Migrated from TestRail C2463705. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
