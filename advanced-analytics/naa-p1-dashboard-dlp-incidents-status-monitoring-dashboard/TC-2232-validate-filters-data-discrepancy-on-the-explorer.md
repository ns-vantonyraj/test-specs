---
schema_version: 1
id: TC-2232
title: 'Validate Filters Data Discrepancy  on the explorer of Unassigned DLP Incidents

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
  - C2462655
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of Unassigned DLP Incidents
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
| 2 | Update the values on the filter: | Dimensions: Incidents Assignee |
| 3 | Incidents Event Date | Measures - Incidents #DLP Incidents |
| 4 | Incidents Alert Type | — |
| 5 | Incidents Assignee | — |
| 6 | Incidents DLP Incident ID | — |
| 7 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Assignee
- Measures - Incidents #DLP Incidents

## Notes

Migrated from TestRail C2462655. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
