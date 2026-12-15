---
schema_version: 1
id: TC-3223
title: 'Validate Filters on theTrend of Files Transferred Overtime by File Size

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
  - C2464443
  jira: []
---

## Objective

Validate Filters on theTrend of Files Transferred Overtime by File Size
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
| 2 | Update the values on the filter: | 1.Dimension - Endpoint Events Event Date |
| 3 | Endpoint Events Event Date | Measures - Endpoint Events Sum - file size" |
| 4 | Endpoint Events Alert (Yes / No) | — |
| 5 | Endpoint Events Username | — |
| 6 | Endpoint Events Policy Name | — |
| 7 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- 1.Dimension - Endpoint Events Event Date
- Measures - Endpoint Events Sum - file size"

## Notes

Migrated from TestRail C2464443. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
