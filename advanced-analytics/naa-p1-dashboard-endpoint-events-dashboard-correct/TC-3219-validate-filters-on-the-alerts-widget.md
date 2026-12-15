---
schema_version: 1
id: TC-3219
title: 'Validate Filters on the #Alerts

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
  - C2464439
  jira: []
---

## Objective

Validate Filters on the #Alerts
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
| 2 | Update the values on the filter: | Measures - Endpoint Events #Alerts |
| 3 | Endpoint Events Event Date | — |
| 4 | Endpoint Events Username | — |
| 5 | Endpoint Events Policy Name | — |
| 6 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- Measures - Endpoint Events #Alerts

## Notes

Migrated from TestRail C2464439. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
