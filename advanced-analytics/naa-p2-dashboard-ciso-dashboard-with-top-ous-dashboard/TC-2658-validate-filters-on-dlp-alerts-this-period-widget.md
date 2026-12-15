---
schema_version: 1
id: TC-2658
title: Validate Filters on DLP Alerts this period  widget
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
  - C2463707
  jira: []
---

## Objective

Validate Filters on DLP Alerts this period  widget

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
| 2 | — | Measures - Alerts #Alerts , Reference Period , Difference ,Previous Period |
| 3 | — | Dimensions - Period Over Period Period Name |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts , Reference Period , Difference ,Previous Period
- Dimensions - Period Over Period Period Name

## Notes

Migrated from TestRail C2463707. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
