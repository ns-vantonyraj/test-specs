---
schema_version: 1
id: TC-2226
title: 'Validate Filters on the explorer of DLP Incidents by Status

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
  - C2462649
  jira: []
---

## Objective

Validate Filters on the explorer of DLP Incidents by Status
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
| 2 | Update the values on the filter: | Dimensions: Incident DLP Incident Status |
| 3 | Incidents Event Date | Measures - Incidents #DLP Incidents,% of Total |
| 4 | Incidents DLP Incident ID | — |
| 5 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Incident DLP Incident Status
- Measures - Incidents #DLP Incidents,% of Total

## Notes

Migrated from TestRail C2462649. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
