---
schema_version: 1
id: TC-2874
title: 'Validate Filters Data Discrepancy on  #Failed Findings by Domain widget'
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
  - C2463923
  jira: []
---

## Objective

Validate Filters Data Discrepancy on  #Failed Findings by Domain widget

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
| 2 | Update the values on the filter: | Measures - SSPM Evaluation Results #Failed Findings |
| 3 | SSPM Evaluation Results Application Name | 2.Dimensions- SSPM Evaluation Results  Domain , SSPM Evaluation Results Application Name |
| 4 | SSPM Evaluation Results Instance Name | — |
| 5 | SSPM Evaluation Results Resource Name | — |
| 6 | SSPM Evaluation Results Rule Severity | — |
| 7 | SSPM Evaluation Results Evaluation Status | — |
| 8 | SSPM Evaluation Results Policy | — |
| 9 | SSPM Evaluation Results MITRE ATT&CK | — |
| 10 | SSPM Evaluation Results Domain | — |

## Expected Results

- Widget data should show :
- Measures - SSPM Evaluation Results #Failed Findings
- 2.Dimensions- SSPM Evaluation Results  Domain , SSPM Evaluation Results Application Name

## Notes

Migrated from TestRail C2463923. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
