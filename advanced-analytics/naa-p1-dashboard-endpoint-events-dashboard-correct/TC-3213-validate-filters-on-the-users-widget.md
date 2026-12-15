---
schema_version: 1
id: TC-3213
title: 'Validate Filters on the #Users

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2464433
  jira: []
---

## Objective

Validate Filters on the #Users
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
| 2 | Update the values on the filter: | Measures - Endpoint Events #Users |
| 3 | Endpoint Events Event Date | — |
| 4 | Endpoint Events Policy Name | — |
| 5 | Endpoint Events Username | — |
| 6 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- Measures - Endpoint Events #Users

## Notes

Migrated from TestRail C2464433. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
