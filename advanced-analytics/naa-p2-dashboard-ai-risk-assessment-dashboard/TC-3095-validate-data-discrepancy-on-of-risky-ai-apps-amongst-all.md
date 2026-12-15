---
schema_version: 1
id: TC-3095
title: Validate Data Discrepancy on % of Risky AI Apps Amongst All AI Apps widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464145
  jira: []
---

## Objective

Validate Data Discrepancy on % of Risky AI Apps Amongst All AI Apps widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Measures - Page Events #Applications, RiskyAppsCount, TotalAIApps |
| 3 | Click on Explore Data from here option | Calculations- %RiskyApps |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications, RiskyAppsCount, TotalAIApps
- Calculations- %RiskyApps

## Notes

Migrated from TestRail C2464145. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
