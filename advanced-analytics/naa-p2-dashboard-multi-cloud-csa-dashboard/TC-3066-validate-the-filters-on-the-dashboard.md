---
schema_version: 1
id: TC-3066
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard Multi Cloud CSA Dashboard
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
  - C2464116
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
| 2 | Date - is in the last 7 days | 2. User should be able to change the filter |
| 3 | Application -  is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | Alert Type -  is any value | — |
| 5 | Apply specific filter | — |
| 6 | Date - is in the last 7 days | — |
| 7 | Application - is Amazon Web Services or Microsoft Azure or Google Cloud Platform | — |
| 8 | Alert Type - is Security Assessment | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464116. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Multi Cloud CSA Dashboard.
