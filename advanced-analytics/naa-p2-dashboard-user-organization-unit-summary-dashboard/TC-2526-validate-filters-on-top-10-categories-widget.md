---
schema_version: 1
id: TC-2526
title: Validate Filters on  Top 10 Categories widget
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
  - C2463575
  jira: []
---

## Objective

Validate Filters on  Top 10 Categories widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Category |
| 3 | Page Events Event Date | Measures - Page Events Sum - Total Bytes |
| 4 | Page Events User | — |
| 5 | Page Events User Group | — |
| 6 | Page Events Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Category
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463575. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
