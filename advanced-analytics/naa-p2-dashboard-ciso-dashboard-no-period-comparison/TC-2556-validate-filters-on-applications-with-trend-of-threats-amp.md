---
schema_version: 1
id: TC-2556
title: Validate Filters on Applications with Trend of Threats &amp; Adoption widget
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
  - C2463605
  jira: []
---

## Objective

Validate Filters on Applications with Trend of Threats &amp; Adoption widget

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
| 2 | — | Measures - Alerts #Alerts, #Policies , Page Events # Users ,Page Events # Applications |
| 3 | — | Dimensions- Alerts Event Week |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts, #Policies , Page Events # Users ,Page Events # Applications
- Dimensions- Alerts Event Week

## Notes

Migrated from TestRail C2463605. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
