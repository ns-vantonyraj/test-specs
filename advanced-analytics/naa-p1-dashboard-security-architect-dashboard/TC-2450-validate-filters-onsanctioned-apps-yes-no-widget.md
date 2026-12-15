---
schema_version: 1
id: TC-2450
title: 'Validate Filters onSanctioned Apps (Yes/No)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Architect Dashboard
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
  - C2462876
  jira: []
---

## Objective

Validate Filters onSanctioned Apps (Yes/No)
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
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Measures - Applications |
| 3 | Page Events Event Date | — |
| 4 | Page Events Access Method | — |

## Expected Results

- "Widget data should show :
- Measures - Applications

## Notes

Migrated from TestRail C2462876. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Architect Dashboard.
