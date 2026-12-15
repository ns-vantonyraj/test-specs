---
schema_version: 1
id: TC-3100
title: Validate Filters on Number of Users Accessing Risky AI Apps widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464150
  jira: []
---

## Objective

Validate Filters on Number of Users Accessing Risky AI Apps widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Event Date |
| 3 | Application Events Event Date | Measures - Application Events #Users |
| 4 | Application Events CCL | — |
| 5 | Application Events Category | — |
| 6 | Application Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Event Date
- Measures - Application Events #Users

## Notes

Migrated from TestRail C2464150. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
