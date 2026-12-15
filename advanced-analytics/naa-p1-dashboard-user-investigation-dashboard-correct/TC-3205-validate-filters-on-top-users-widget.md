---
schema_version: 1
id: TC-3205
title: Validate Filters on Top Users  widget
product: Advanced Analytics
feature: NAA P1 Dashboard User Investigation Dashboard - correct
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
  - C2464425
  jira: []
---

## Objective

Validate Filters on Top Users  widget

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
| 2 | Update the values on the filter: | Dimensions  -  Applications Event Users |
| 3 | Application Events Event Date | 2.Measures - Application Events #Events |
| 4 | Application Events Activity | — |
| 5 | Application Events Application | — |
| 6 | Application Events Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions  -  Applications Event Users
- 2.Measures - Application Events #Events

## Notes

Migrated from TestRail C2464425. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Investigation Dashboard - correct.
