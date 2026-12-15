---
schema_version: 1
id: TC-2264
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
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
  - C2462688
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
| 2 | Time Period - is in the last 7 days | User should be able to change the filter |
| 3 | User - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Application - is any value | — |
| 5 | Sanctioned (Yes / No) - Yes No | — |
| 6 | Apply specific filter | — |
| 7 | Time Period - is in May 2025 | — |
| 8 | User - is not blank | — |
| 9 | Application - is any value | — |
| 10 | Sanctioned (Yes / No) - Yes | — |
| 11 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462688. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
