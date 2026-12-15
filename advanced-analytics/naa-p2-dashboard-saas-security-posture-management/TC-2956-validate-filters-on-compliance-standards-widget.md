---
schema_version: 1
id: TC-2956
title: Validate Filters on Compliance Standards widget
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
  - C2464005
  jira: []
---

## Objective

Validate Filters on Compliance Standards widget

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
| 2 | Update the values on the filter: | Dimensions - Compliance Standard |
| 3 | SSPM Evaluation Results Compliance Standard | Measures - Total Findings |
| 4 | SSPM Evaluation Results Application Name | — |
| 5 | SSPM Evaluation Results Instance Name | — |
| 6 | SSPM Evaluation Results Resource Name | — |
| 7 | SSPM Evaluation Results Rule Severity | — |
| 8 | SSPM Evaluation Results Evaluation Status | — |
| 9 | SSPM Evaluation Results Policy | — |

## Expected Results

- Widget data should show :
- Dimensions - Compliance Standard
- Measures - Total Findings

## Notes

Migrated from TestRail C2464005. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
