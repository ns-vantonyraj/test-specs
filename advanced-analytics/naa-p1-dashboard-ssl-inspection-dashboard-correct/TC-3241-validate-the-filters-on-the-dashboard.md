---
schema_version: 1
id: TC-3241
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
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
  - C2464461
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
| 2 | Event Date - is in the last 1 complete day | 2. User should be able to change the filter |
| 3 | Hostname/Domain - is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | Apply specific filter | — |
| 5 | Event Date - is in the last 1 complete day | — |
| 6 | Hostname/Domain - is not | — |
| 7 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464461. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
