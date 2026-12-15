---
schema_version: 1
id: TC-2236
title: 'Validate Filters Data Discrepancy on  on the explorer of Top Open DLP Incidents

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
  - C2462659
  jira: []
---

## Objective

Validate Filters Data Discrepancy on  on the explorer of Top Open DLP Incidents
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
| 2 | Update the values on the filter: | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time |
| 3 | Incidents Event Date | — |
| 4 | Incidents Alert Type | — |
| 5 | Incidents DLP Incident ID | — |
| 6 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time

## Notes

Migrated from TestRail C2462659. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
