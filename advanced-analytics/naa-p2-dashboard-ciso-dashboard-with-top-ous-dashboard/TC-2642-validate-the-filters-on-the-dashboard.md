---
schema_version: 1
id: TC-2642
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463691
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
| 2 | Time Period - is from 2024/11/01 until 2024/11/30 | User should be able to change the filter |
| 3 | Period over Period Timeframe - is Months | Filter values on AWS looker should match the GCP looker |
| 4 | Period over Period Reference Date - is on 2024/11/01 | — |
| 5 | Apply specific filter | — |
| 6 | Time Period - is from 2024/12/01 until 2024/11/31 | — |
| 7 | Period over Period Timeframe - is Weeks | — |
| 8 | Period over Period Reference Date - is on 2024/12/01 | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463691. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
