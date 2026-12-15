---
schema_version: 1
id: TC-3217
title: 'Validate Filters on the#Files Transferred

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
  - C2464437
  jira: []
---

## Objective

Validate Filters on the#Files Transferred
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
| 2 | Update the values on the filter: | Measures - #Files |
| 3 | Endpoint Events Event Date | — |
| 4 | Endpoint Events Username | — |
| 5 | Endpoint Events Policy Name | — |
| 6 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- Measures - #Files

## Notes

Migrated from TestRail C2464437. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
