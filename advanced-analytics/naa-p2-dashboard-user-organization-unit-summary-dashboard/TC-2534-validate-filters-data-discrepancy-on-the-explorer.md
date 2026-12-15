---
schema_version: 1
id: TC-2534
title: Validate Filters Data Discrepancy  on the explorer of Application Activities widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463583
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of Application Activities widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Event Timestamp, Application Events Application, Application Events Category, Application Events User |
| 3 | Application Events Event Date | — |
| 4 | Application Events User | — |
| 5 | Application Events User Group | — |
| 6 | Application Events Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Event Timestamp, Application Events Application, Application Events Category, Application Events User

## Notes

Migrated from TestRail C2463583. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
