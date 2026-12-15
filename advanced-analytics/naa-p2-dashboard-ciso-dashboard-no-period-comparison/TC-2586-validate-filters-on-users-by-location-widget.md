---
schema_version: 1
id: TC-2586
title: Validate Filters on Users by Location widget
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
  - C2463635
  jira: []
---

## Objective

Validate Filters on Users by Location widget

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
| 2 | Update the values on the filter: | Measures - Page Events #Events , Page Events #Users,Page Events #Applications |
| 3 | Page Events Source City | Dimensions- Page Events Source Location , Page Events Source City |
| 4 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Events , Page Events #Users,Page Events #Applications
- Dimensions- Page Events Source Location , Page Events Source City

## Notes

Migrated from TestRail C2463635. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
