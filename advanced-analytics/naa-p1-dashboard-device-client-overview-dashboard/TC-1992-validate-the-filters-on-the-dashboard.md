---
schema_version: 1
id: TC-1992
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Device Client Overview-Dashboard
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
  - C2462252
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
| 2 | Event Timestamp Date - Last 7 Days | User should be able to change the filter |
| 3 | Hostname- is any value | Filter values on AWS looker should match the GCP looker |
| 4 | User- is any value | — |
| 5 | OS- is any value | — |
| 6 | User Group- is any value | — |
| 7 | Current Client Status Update Reason- is any value | — |
| 8 | Apply specific filter | — |
| 9 | Event Timestamp Date - Last 90 Days | — |
| 10 | Hostname - contains 023ElfNuT2 | — |
| 11 | User- starts with clientstatus023ElfNuT2@netskope.com | — |
| 12 | OS- is Windows | — |
| 13 | User Group- is DATAQE/NAA_GROUP | — |
| 14 | Current Client Status Update Reason- ends with Admin Enabled | — |
| 15 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462252. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Device Client Overview-Dashboard.
