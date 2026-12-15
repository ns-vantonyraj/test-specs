---
schema_version: 1
id: TC-2552
title: Validate Filters on Applications with Total Applications accessed this period widget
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
  - C2463601
  jira: []
---

## Objective

Validate Filters on Applications with Total Applications accessed this period widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Page Events #Applications |
| 3 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications

## Notes

Migrated from TestRail C2463601. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
