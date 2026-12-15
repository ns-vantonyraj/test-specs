---
schema_version: 1
id: TC-2530
title: Validate filters on Top 20 Activities widget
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
  - C2463579
  jira: []
---

## Objective

Validate filters on Top 20 Activities widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Activity |
| 3 | Application Events Activity | Measures - Application Events #Events, Page Events Sum - File Size |
| 4 | Application Events Event Date | — |
| 5 | Application Events User | — |
| 6 | Application Events User Group | — |
| 7 | Application Events Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Activity
- Measures - Application Events #Events, Page Events Sum - File Size

## Notes

Migrated from TestRail C2463579. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
