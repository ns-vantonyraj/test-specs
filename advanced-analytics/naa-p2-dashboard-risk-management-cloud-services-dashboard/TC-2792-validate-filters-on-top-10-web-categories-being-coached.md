---
schema_version: 1
id: TC-2792
title: Validate Filters on  Top 10 Web Categories Being Coached widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463841
  jira: []
---

## Objective

Validate Filters on  Top 10 Web Categories Being Coached widget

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
| 2 | — | Measures -  Alerts #Alerts |
| 3 | — | 2.Dimensions -  Alerts Category |

## Expected Results

- Widget data should show :
- Measures -  Alerts #Alerts
- 2.Dimensions -  Alerts Category

## Notes

Migrated from TestRail C2463841. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
