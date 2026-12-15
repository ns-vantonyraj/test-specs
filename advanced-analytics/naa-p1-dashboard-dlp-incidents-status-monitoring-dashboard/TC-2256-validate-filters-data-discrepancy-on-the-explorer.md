---
schema_version: 1
id: TC-2256
title: 'Validate Filters  Data Discrepancy on the explorer of Average Time to Close (hrs)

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
  - C2462679
  jira: []
---

## Objective

Validate Filters  Data Discrepancy on the explorer of Average Time to Close (hrs)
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
| 2 | Update the values on the filter: | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents Object Name,  Incidents DLP Incident Status, Incidents Historical DLP Incident Status, Incidents Historical DLP Incident Status Last updated time, Resolution Time (Hours) |
| 3 | Incidents Event Date | Calculations - Resolution Time (Days), Unique Resolution Time, Total time to Resolution/Close, Mean |
| 4 | Incidents Alert Type | — |
| 5 | Incidents DLP Incident ID | — |
| 6 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents Object Name,  Incidents DLP Incident Status, Incidents Historical DLP Incident Status, Incidents Historical DLP Incident Status Last updated time, Resolution Time (Hours)
- Calculations - Resolution Time (Days), Unique Resolution Time, Total time to Resolution/Close, Mean

## Notes

Migrated from TestRail C2462679. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
