---
schema_version: 1
id: TC-3229
title: 'Validate Filters on the Files Triggering Alerts &amp; Action Taken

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
  - C2464449
  jira: []
---

## Objective

Validate Filters on the Files Triggering Alerts &amp; Action Taken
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
| 2 | Update the values on the filter: | 1.Dimension - Endpoint Events Event Destination File Name, Endpoint Events File Type, Endpoint Events File origin, Endpoint Events Action |
| 3 | Endpoint Events Event Date | Measures - Endpoint Events #Alerts |
| 4 | Endpoint Events Alert (Yes / No) | — |
| 5 | Endpoint Events # Alerts | — |
| 6 | Endpoint Events Username | — |
| 7 | Endpoint Events Policy Name | — |
| 8 | Endpoint Events Hardware Device Type | — |

## Expected Results

- Widget data should show :
- 1.Dimension - Endpoint Events Event Destination File Name, Endpoint Events File Type, Endpoint Events File origin, Endpoint Events Action
- Measures - Endpoint Events #Alerts

## Notes

Migrated from TestRail C2464449. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
