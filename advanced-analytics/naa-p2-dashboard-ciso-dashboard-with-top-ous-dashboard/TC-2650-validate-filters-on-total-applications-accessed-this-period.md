---
schema_version: 1
id: TC-2650
title: Validate Filters on Total Applications accessed this period widget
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
  - C2463699
  jira: []
---

## Objective

Validate Filters on Total Applications accessed this period widget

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
| 2 | — | Measures - Page Events #Applications |
| 3 | — | Dimensions - Period Over Period Period Name |
| 4 | — | Calculations - Reference Period , Difference ,Previous Period |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications
- Dimensions - Period Over Period Period Name
- Calculations - Reference Period , Difference ,Previous Period

## Notes

Migrated from TestRail C2463699. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
