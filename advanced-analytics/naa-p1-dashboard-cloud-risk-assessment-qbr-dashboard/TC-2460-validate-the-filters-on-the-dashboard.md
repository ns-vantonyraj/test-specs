---
schema_version: 1
id: TC-2460
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462886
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
| 2 | Event  Date - is in the last 7 days | User should be able to change the filter |
| 3 | Access Method - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Managed/Sanctioned Apps (Yes / No) - any value | — |
| 5 | Apply specific filter | — |
| 6 | Event  Date - is any time | — |
| 7 | Access Method - contains any value | — |
| 8 | Managed/Sanctioned Apps (Yes / No) - Yes | — |
| 9 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462886. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
