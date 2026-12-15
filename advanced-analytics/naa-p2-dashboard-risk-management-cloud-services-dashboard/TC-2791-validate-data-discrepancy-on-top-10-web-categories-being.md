---
schema_version: 1
id: TC-2791
title: Validate Data Discrepancy on Top 10 Web Categories Being Coached  widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463840
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Web Categories Being Coached  widget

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
| 2 | On the widget click the hamburger button | Measures -  Alerts #Alerts |
| 3 | Click on Explore Data from here option | 2.Dimensions -  Alerts Category |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Alerts #Alerts
- 2.Dimensions -  Alerts Category

## Notes

Migrated from TestRail C2463840. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
