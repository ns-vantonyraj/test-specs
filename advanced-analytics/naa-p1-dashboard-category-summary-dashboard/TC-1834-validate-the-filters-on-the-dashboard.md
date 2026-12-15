---
schema_version: 1
id: TC-1834
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462083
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
| 3 | Category - is Cloud Storage | Filter values on AWS looker should match the GCP looker |
| 4 | Sanctioned - is any value | — |
| 5 | Apply specific filter | — |
| 6 | Time Period - is in the year 2024 | — |
| 7 | Category - is Cloud Storage or Adobe Category | — |
| 8 | Sanctioned - is Yes | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462083. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
