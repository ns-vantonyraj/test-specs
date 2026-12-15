---
schema_version: 1
id: TC-2800
title: Validate Filters on  Blocked Categories widget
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
  - C2463849
  jira: []
---

## Objective

Validate Filters on  Blocked Categories widget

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
| 2 | — | Measures - Alerts#Blocked Events |
| 3 | — | 2.Dimensions - Alerts Category |
| 4 | — | 3.Calcualtions - Category ,#Blocked Events |

## Expected Results

- Widget data should show :
- Measures - Alerts#Blocked Events
- 2.Dimensions - Alerts Category
- 3.Calcualtions - Category ,#Blocked Events

## Notes

Migrated from TestRail C2463849. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
