---
schema_version: 1
id: TC-2560
title: 'Validate Filters on Top 15 Categories by # of DLP Alerts widget'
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
  - C2463609
  jira: []
---

## Objective

Validate Filters on Top 15 Categories by # of DLP Alerts widget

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
| 3 | — | Dimensions-  Alerts DLP Rule Severity ,Alerts Category |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts
- Dimensions-  Alerts DLP Rule Severity ,Alerts Category

## Notes

Migrated from TestRail C2463609. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
