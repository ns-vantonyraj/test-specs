---
schema_version: 1
id: TC-2954
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management - Compliance Dashboard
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
  - C2464003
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
| 2 | Compliance Standard- AICPA-SOC-TSC-2017 | 2. User should be able to change the filters |
| 3 | Application Name - is any value | 3. Invalid search on the filters should display an error message |
| 4 | Instance Name - is any value | 4. Filter values on AWS looker should match the GCP looker |
| 5 | Resource Name - is any value | — |
| 6 | Rule Severity- is any value | — |
| 7 | Evaluation Status - is any value | — |
| 8 | Policy - is any value | — |
| 9 | Apply specific filter | — |
| 10 | Validate all the values inside the filters | — |

## Expected Results

- 1. Filters should be present with default values
- 2. User should be able to change the filters
- 3. Invalid search on the filters should display an error message
- 4. Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2464003. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
