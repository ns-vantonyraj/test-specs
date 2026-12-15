---
schema_version: 1
id: TC-2522
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463571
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
| 4 | User Group - is any value | — |
| 5 | Organization Unit - is any value | — |
| 6 | Apply specific filter | — |
| 7 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463571. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
