---
schema_version: 1
id: TC-2854
title: Validate the filters on the dashboard
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management Dashboard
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
  - C2463903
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
| 2 | Application Name- is any value | User should be able to change the filter |
| 3 | Instance Name - is any value | Filter values on AWS looker should match the GCP looker |
| 4 | Resource Name- is any value | — |
| 5 | Rule Severity - is any value | — |
| 6 | Evaluation Status - is any value | — |
| 7 | Policy - is any value | — |
| 8 | MITRE ATT&CK - is any value | — |
| 9 | Domain - is any value | — |
| 10 | Apply specific filter | — |
| 11 | Application Name- is any value | — |
| 12 | Instance Name - is any value | — |
| 13 | Resource Name- is any value | — |
| 14 | Rule Severity - is any value | — |
| 15 | Evaluation Status - is any value | — |
| 16 | Policy - is any value | — |
| 17 | MITRE ATT&CK -  is Execution | — |
| 18 | Domain - is IAM | — |
| 19 | Validate all the values inside the filters | — |

## Expected Results

- Filter should be present with default value
- User should be able to change the filter
- Filter values on AWS looker should match the GCP looker

## Notes

Migrated from TestRail C2463903. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
