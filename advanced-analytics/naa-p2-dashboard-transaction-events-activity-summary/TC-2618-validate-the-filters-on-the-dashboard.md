---
schema_version: 1
id: TC-2618
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard Transaction Events - Activity Summary Dashboard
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
  - C2463667
  jira: []
---

## Objective

Validate the filters on the dashboard

## Preconditions

- 1. Filtes should be populated with values

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Validate the following filters on top of the dashboard with default values: | 1. Filter should be present with default value |
| 2 | Event Date - Today | 2. User should be able to change the filter |
| 3 | Transaction ID - is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | User - is any value | — |
| 5 | URL - is any value | — |
| 6 | Application - is any value | — |
| 7 | Site - is any value | — |
| 8 | Apply specific filter | — |
| 9 | Event Date - Yesterday | — |
| 10 | Transaction ID - is any value | — |
| 11 | User - is any value | — |
| 12 | URL - is any value | — |
| 13 | Application - is any value | — |
| 14 | Site - is any value | — |
| 15 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463667. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Transaction Events - Activity Summary Dashboard.
