---
schema_version: 1
id: TC-2082
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462389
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
| 1 | Validate the following filters on top of the dashboard with default values: | Filters should be present with default values |
| 2 | Time Period - is in the last 7 days | User should be able to change the filters |
| 3 | Application - is any value | Invalid search on the filters should display an error message |
| 4 | Sanctioned- is any value | Filter values on AWS looker should match the GCP looker |
| 5 | Organization Unit Level1- is any value | — |
| 6 | Apply specific filter | — |
| 7 | Time Period - is in the last 5 days | — |
| 8 | Application - is 095b1c22-3510-4de0-86bf-018589bb3537 | — |
| 9 | Sanctioned- is Yes | — |
| 10 | Organization Unit Level1- is 00NNe9q7h5igvKx3fmYH | — |
| 11 | Enter an invalid search term and attempt to search on the following filters: | — |
| 12 | Application | — |
| 13 | Sanctioned | — |
| 14 | Organization Unit Level 1 | — |
| 15 | Validate all the values inside the filters | — |

## Expected Results

- Filters should be present with default values
- User should be able to change the filters
- Invalid search on the filters should display an error message
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462389. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
