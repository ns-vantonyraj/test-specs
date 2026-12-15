---
schema_version: 1
id: TC-3076
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS CSA Dashboard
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
  - C2464126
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
| 2 | CSP Filter - is Amazon S3 or Azure Blob Storage or GCP Storage | User should be able to change the filters |
| 3 | Time - is in the last 7 days | Invalid search on the filters should display an error message |
| 4 | Instance ID - is any value | Filter values on AWS looker should match the GCP looker |
| 5 | Instance Name - is any value | — |
| 6 | Apply specific filter | — |
| 7 | CSP Filter - is Amazon S3 or Azure Blob Storage or GCP Storage | — |
| 8 | Time - is in the last 7 days | — |
| 9 | Instance ID - is 12334435 | — |
| 10 | Instance Name - is any value | — |
| 11 | Validate all the values inside the filters | — |

## Expected Results

- Filters should be present with default values
- User should be able to change the filters
- Invalid search on the filters should display an error message
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464126. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
