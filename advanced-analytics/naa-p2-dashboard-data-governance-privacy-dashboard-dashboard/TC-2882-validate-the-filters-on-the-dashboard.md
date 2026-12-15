---
schema_version: 1
id: TC-2882
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463931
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
| 2 | Time Period- is in the last 7 days | 2. User should be able to change the filter |
| 3 | Organization Unit - is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | User Group - is any value | — |
| 5 | Apply specific filter | — |
| 6 | Time Period- is in the last 2 weeks | — |
| 7 | Organization Unit - is Data QE Testing | — |
| 8 | User Group - is dataqe/naa_group1 | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463931. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
