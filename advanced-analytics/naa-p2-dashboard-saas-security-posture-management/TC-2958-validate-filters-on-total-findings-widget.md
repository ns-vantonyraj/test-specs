---
schema_version: 1
id: TC-2958
title: 'Validate Filters on Total #Findings widget'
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
  - C2464007
  jira: []
---

## Objective

Validate Filters on Total #Findings widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | "1. Go to Explorer | Widget data should show : |
| 2 | Update the values on the filter: | Measures - Count of Total Findings |
| 3 | SSPM Evaluation Results Compliance Standard | — |
| 4 | SSPM Evaluation Results Application Name | — |
| 5 | SSPM Evaluation Results Instance Name | — |
| 6 | SSPM Evaluation Results Resource Name | — |
| 7 | SSPM Evaluation Results Rule Severity | — |
| 8 | SSPM Evaluation Results Evaluation Status | — |
| 9 | SSPM Evaluation Results Policy | — |
| 10 | " | — |

## Expected Results

- Widget data should show :
- Measures - Count of Total Findings

## Notes

Migrated from TestRail C2464007. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
