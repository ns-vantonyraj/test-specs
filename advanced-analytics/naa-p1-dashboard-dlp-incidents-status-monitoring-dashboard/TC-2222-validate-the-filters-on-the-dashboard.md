---
schema_version: 1
id: TC-2222
title: Validate the filters on the dashboard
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
  - C2462645
  jira: []
---

## Objective

Validate the filters on the dashboard

## Preconditions

- Filtes should be populated with values

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Validate the following filters on top of the dashboard with default values: | Filter should be present with default value |
| 2 | Incident Creation Date - Last 7 Days | User should be able to change the filter |
| 3 | DLP Incident Status - Open/Outstanding Incidents - is not Closed or Resolved or Reported or closed | Filter values on AWS looker should match the GCP looker |
| 4 | DLP Incident Status - Incident Resolution - is closed or Closed or resolve or Resolved | — |
| 5 | Apply specific filter | — |
| 6 | Incident Creation Date - Last 90 Days | — |
| 7 | DLP Incident Status - Open/Outstanding Incidents - contains Closed or Resolved | — |
| 8 | DLP Incident Status - Incident Resolution - is not blank | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462645. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Incidents Status Monitoring  Dashboard.
