---
schema_version: 1
id: TC-3378
title: Validate Data Discrepancy on % of Apps with Poor Trust Score widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464774
  jira: []
---

## Objective

Validate Data Discrepancy on % of Apps with Poor Trust Score widget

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
| 2 | On the widget click the hamburger button | Measures - Page Events #Applications, #OfRiskyApps |
| 3 | Click on Explore Data from here option | Calculations - %OfRiskyApps |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications, #OfRiskyApps
- Calculations - %OfRiskyApps

## Notes

Migrated from TestRail C2464774. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
