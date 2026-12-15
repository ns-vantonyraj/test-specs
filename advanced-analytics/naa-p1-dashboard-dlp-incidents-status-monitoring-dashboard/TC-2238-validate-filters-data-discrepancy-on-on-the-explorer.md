---
schema_version: 1
id: TC-2238
title: 'Validate Filters Data Discrepancy on on the explorer of Aging Incidents - Incidents Not Updated
  &gt; 7 Days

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
  - C2462661
  jira: []
---

## Objective

Validate Filters Data Discrepancy on on the explorer of Aging Incidents - Incidents Not Updated &gt; 7 Days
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
| 2 | Update the values on the filter: | Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time, Current Timestamp |
| 3 | Incidents Event Date | Calculations - Last Status Update time(Days), Aging Incident |
| 4 | Incidents Alert Type | — |
| 5 | Incidents DLP Incident ID | — |
| 6 | Incidents DLP Incident Status | — |

## Expected Results

- Widget data should show :
- Dimensions: Incidents Event Date, Incidents DLP Incident ID, Incidents DLP Incident Status, Incidents Object Name, Incidents Policy Name, Incidents DLP Rule Count, Incidents Historical DLP Incident Status Last updated time, Current Timestamp
- Calculations - Last Status Update time(Days), Aging Incident

## Notes

Migrated from TestRail C2462661. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
