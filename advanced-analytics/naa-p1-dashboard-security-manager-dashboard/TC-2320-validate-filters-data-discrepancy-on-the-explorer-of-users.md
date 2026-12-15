---
schema_version: 1
id: TC-2320
title: 'Validate Filters Data Discrepancy on the explorer of Users

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Manager-Dashboard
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
  - C2462745
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Users
widget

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
| 2 | Update the values on the filter: | Measures - Application Events #Users |
| 3 | Application Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Users

## Notes

Migrated from TestRail C2462745. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
