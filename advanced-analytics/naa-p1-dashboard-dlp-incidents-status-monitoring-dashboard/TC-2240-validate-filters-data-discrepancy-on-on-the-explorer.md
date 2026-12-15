---
schema_version: 1
id: TC-2240
title: 'Validate Filters Data Discrepancy on  on the explorer of Weekly Incident Count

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
  - C2462663
  jira: []
---

## Objective

Validate Filters Data Discrepancy on  on the explorer of Weekly Incident Count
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
| 2 | Update the values on the filter: | Dimensions - Incidents Event Week |
| 3 | Incidents Event Date | Measures - Incidents #DLP Incidents, % change from previous week |
| 4 | Incidents Alert Type | — |
| 5 | Incidents DLP Incident ID | — |

## Expected Results

- Widget data should show :
- Dimensions - Incidents Event Week
- Measures - Incidents #DLP Incidents, % change from previous week

## Notes

Migrated from TestRail C2462663. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
