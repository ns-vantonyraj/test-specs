---
schema_version: 1
id: TC-3263
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Firewall Discovery Dashboard - correct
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
  - C2464483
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
| 2 | Event Date - Last 7 Days | User should be able to change the filter |
| 3 | Traffic Type - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | User Group - is any value | — |
| 5 | Apply specific filter | — |
| 6 | Event Date - Last 7 Days | — |
| 7 | Traffic Type - is Web | — |
| 8 | User Group - is dataqe/naa_group2 | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464483. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
