---
schema_version: 1
id: TC-3211
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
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
  - C2464431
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
| 3 | Username - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Policy Name - is any value | — |
| 5 | Hardware Device Type - is any value | — |
| 6 | Apply specific filter | — |
| 7 | Event Date - Last 7 Days | — |
| 8 | Username - is 000383be-7fb0-442b-8bd0-0916ee134135-1739959552936969424 | — |
| 9 | Policy Name - is ALVBdkRXLNkOptyb | — |
| 10 | Hardware Device Type - is SanDisk | — |
| 11 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464431. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
