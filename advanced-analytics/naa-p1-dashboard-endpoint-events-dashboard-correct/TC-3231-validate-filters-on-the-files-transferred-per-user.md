---
schema_version: 1
id: TC-3231
title: 'Validate Filters on the #Files Transferred per User, by Device Type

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
  - C2464451
  jira: []
---

## Objective

Validate Filters on the #Files Transferred per User, by Device Type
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
| 2 | Update the values on the filter: | 1.Dimension - Endpoint Events Username, Endpoint Events Hardware Device Type |
| 3 | Endpoint Events Event Date | Measures - #Files |
| 4 | Endpoint Events # Files | — |
| 5 | Endpoint Events Username | — |
| 6 | Endpoint Events Policy Name | — |
| 7 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- 1.Dimension - Endpoint Events Username, Endpoint Events Hardware Device Type
- Measures - #Files

## Notes

Migrated from TestRail C2464451. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
