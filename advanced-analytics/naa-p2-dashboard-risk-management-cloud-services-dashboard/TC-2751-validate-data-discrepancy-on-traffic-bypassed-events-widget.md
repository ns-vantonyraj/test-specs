---
schema_version: 1
id: TC-2751
title: Validate Data Discrepancy on Traffic Bypassed (#Events)  widget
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
  - C2463800
  jira: []
---

## Objective

Validate Data Discrepancy on Traffic Bypassed (#Events)  widget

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
| 2 | On the widget click the hamburger button | Measures -Page Events #Events |
| 3 | Click on Explore Data from here option | 2.Dimensions - Page Events SSL Decrypt Policy (Yes / No) ,Page Events Bypass Traffic (Yes / No) |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -Page Events #Events
- 2.Dimensions - Page Events SSL Decrypt Policy (Yes / No) ,Page Events Bypass Traffic (Yes / No)

## Notes

Migrated from TestRail C2463800. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
