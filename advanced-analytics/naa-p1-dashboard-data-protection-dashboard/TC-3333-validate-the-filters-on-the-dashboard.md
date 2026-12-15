---
schema_version: 1
id: TC-3333
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464698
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
| 2 | Time Period - is from 2024/03/01 until 2024/04/01 | User should be able to change the filter |
| 3 | Sanctioned - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Period over Period Timeframe - is Months | — |
| 5 | Period over Period Reference Date - is on 2024/03/01 | — |
| 6 | Apply specific filter | — |
| 7 | Time Period - is from 2024/03/01 until 2024/04/01 | — |
| 8 | Sanctioned - is No | — |
| 9 | Period over Period Timeframe - is Weeks | — |
| 10 | Period over Period Reference Date - is on 2024/03/01 | — |
| 11 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464698. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
