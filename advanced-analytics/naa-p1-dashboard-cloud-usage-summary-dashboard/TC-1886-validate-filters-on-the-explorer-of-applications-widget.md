---
schema_version: 1
id: TC-1886
title: 'Validate Filters on the explorer of Applications

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Usage Summary-Dashboard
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
  - C2462146
  jira: []
---

## Objective

Validate Filters on the explorer of Applications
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
| 2 | Update the values on the filter: | Measures - Page Events #Applications |
| 3 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events #Applications

## Notes

Migrated from TestRail C2462146. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
