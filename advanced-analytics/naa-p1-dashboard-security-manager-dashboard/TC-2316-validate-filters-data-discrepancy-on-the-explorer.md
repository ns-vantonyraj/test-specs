---
schema_version: 1
id: TC-2316
title: 'Validate Filters Data Discrepancy on the explorer of Applications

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
  - C2462741
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Applications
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
| 2 | Update the values on the filter: | Measures - Application Events #Applications |
| 3 | Ápplication Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Applications

## Notes

Migrated from TestRail C2462741. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Manager-Dashboard.
