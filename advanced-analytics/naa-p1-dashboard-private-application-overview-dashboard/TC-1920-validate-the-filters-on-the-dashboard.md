---
schema_version: 1
id: TC-1920
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Private Application Overview-dashboard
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
  - C2462180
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
| 2 | Event  Date - is in the last 6 months | User should be able to change the filter |
| 3 | Application Destination - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | User Filtering - is any value | — |
| 5 | Publisher CN - is not null | — |
| 6 | Traffic Type - is PrivateApp | — |
| 7 | Apply specific filter | — |
| 8 | Event  Date - is in the last 6 days | — |
| 9 | Application Destination - contains any value | — |
| 10 | User Filtering - contains any value | — |
| 11 | Publisher CN - is any value | — |
| 12 | Traffic Type - contains PrivateApp | — |
| 13 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462180. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Private Application Overview-dashboard.
