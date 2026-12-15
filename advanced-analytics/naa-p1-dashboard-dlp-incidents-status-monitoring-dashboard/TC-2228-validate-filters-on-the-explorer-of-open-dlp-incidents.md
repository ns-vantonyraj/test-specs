---
schema_version: 1
id: TC-2228
title: 'Validate Filters on the explorer of Open DLP Incidents

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Incidents Status Monitoring  Dashboard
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
  - C2462651
  jira: []
---

## Objective

Validate Filters on the explorer of Open DLP Incidents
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
| 2 | Update the values on the filter: | Dimensions: Total |
| 3 | Incidents Event Date | Measures - Incidents #DLP Incidents |
| 4 | Incidents Alert Type | — |
| 5 | Incidents DLP Incident ID | — |
| 6 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Total
- Measures - Incidents #DLP Incidents

## Notes

Migrated from TestRail C2462651. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
