---
schema_version: 1
id: TC-2376
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462802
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
| 2 | Event  Date - Last 7 Days | User should be able to change the filter |
| 3 | Application Instance ID - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Apply specific filter | — |
| 5 | Event Timestamp Date - Last 90 Days | — |
| 6 | Application Instance ID - contains any value | — |
| 7 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2462802. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
