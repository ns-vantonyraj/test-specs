---
schema_version: 1
id: TC-2544
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463593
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
| 2 | Time Period - is in the last 7 days | 2. User should be able to change the filter |
| 3 | Apply specific filter | 3. Filter values on AWS looker should match the GCP looker |
| 4 | Time Period - is in the last 1 Week | — |
| 5 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463593. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
