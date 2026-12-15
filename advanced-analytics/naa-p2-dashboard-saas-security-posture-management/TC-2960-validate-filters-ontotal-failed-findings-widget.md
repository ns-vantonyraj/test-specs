---
schema_version: 1
id: TC-2960
title: 'Validate filters onTotal #Failed Findings widget'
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
  - C2464009
  jira: []
---

## Objective

Validate filters onTotal #Failed Findings widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures -  Total Findings |
| 3 | SSPM Evaluation Results Evaluation Status | — |
| 4 | SSPM Evaluation Results Compliance Standard | — |
| 5 | SSPM Evaluation Results Application Name | — |
| 6 | SSPM Evaluation Results Instance Name | — |
| 7 | SSPM Evaluation Results Resource Name | — |
| 8 | SSPM Evaluation Results Rule Severity | — |
| 9 | SSPM Evaluation Results Policy | — |

## Expected Results

- Widget data should show :
- Measures -  Total Findings

## Notes

Migrated from TestRail C2464009. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
