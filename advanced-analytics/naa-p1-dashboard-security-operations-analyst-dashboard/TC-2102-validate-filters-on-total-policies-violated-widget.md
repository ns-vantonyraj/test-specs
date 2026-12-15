---
schema_version: 1
id: TC-2102
title: 'Validate Filters on Total Policies Violated

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Security Operations Analyst_Dashboard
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
  - C2462409
  jira: []
---

## Objective

Validate Filters on Total Policies Violated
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
| 2 | Update the values on the filter: | Measures - Policies |
| 3 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Policies

## Notes

Migrated from TestRail C2462409. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
