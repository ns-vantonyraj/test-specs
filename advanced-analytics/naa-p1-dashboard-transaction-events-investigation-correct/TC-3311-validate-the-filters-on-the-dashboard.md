---
schema_version: 1
id: TC-3311
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Transaction Events Investigation - correct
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
  - C2464531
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
| 2 | Event Date - Today | 2. User should be able to change the filter |
| 3 | Domain - is any value | 3. Filter values on AWS looker should match the GCP looker |
| 4 | URI - is any value | — |
| 5 | Host - is any value | — |
| 6 | Transaction ID - is any value | — |
| 7 | Alert Type - is any value | — |
| 8 | Alert Name - is any value | — |
| 9 | User - is any value | — |
| 10 | Action (Yes / No) - is any value | — |
| 11 | Apply specific filter | — |
| 12 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filter should be present with default value
- 2. User should be able to change the filter
- 3. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464531. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Transaction Events Investigation - correct.
