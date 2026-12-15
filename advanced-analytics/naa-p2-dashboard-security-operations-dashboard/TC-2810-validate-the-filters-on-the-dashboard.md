---
schema_version: 1
id: TC-2810
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463859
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
| 2 | Time Period - is from 2025/06/01 until 2025/06/30 | 2. User should be able to change the filter |
| 3 | Period over Period Timeframe- is Months | 3. Filter values on AWS looker should match the GCP looker |
| 4 | Period over Period Reference Date - is on 2025/06/01 | — |
| 5 | Organization Unit - is any value | — |
| 6 | Apply specific filter | — |
| 7 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463859. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
