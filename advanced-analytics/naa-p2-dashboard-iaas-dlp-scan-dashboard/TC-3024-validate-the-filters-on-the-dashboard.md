---
schema_version: 1
id: TC-3024
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS DLP Scan Dashboard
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
  - C2464074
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
| 1 | Validate the following filters on top of the dashboard with default values: | 1. Filters should be present with default values |
| 2 | Time - is in the last 7 days | 2. User should be able to change the filters |
| 3 | Application -is any value | 3. Invalid search on the filters should display an error message |
| 4 | Access Method - is any value | 4. Filter values on AWS looker should match the GCP looker |
| 5 | Object - is any value | — |
| 6 | Apply specific filter | — |
| 7 | Time - is in the last 7 days | — |
| 8 | Application - is Amazon S3 or Azure Blob Storage or GCP Storage | — |
| 9 | Access Method - is API Connector | — |
| 10 | Object - is "100KB.jpg_20170904-000336_demo.jpg'" | — |
| 11 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filters should be present with default values
- 2. User should be able to change the filters
- 3. Invalid search on the filters should display an error message
- 4. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464074. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
