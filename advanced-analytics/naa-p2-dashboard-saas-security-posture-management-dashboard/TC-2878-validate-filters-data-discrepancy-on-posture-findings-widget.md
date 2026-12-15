---
schema_version: 1
id: TC-2878
title: Validate Filters Data Discrepancy on Posture Findings widget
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
  - C2463927
  jira: []
---

## Objective

Validate Filters Data Discrepancy on Posture Findings widget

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
| 2 | Update the values on the filter: | 1.Dimensions- Count of Findings,  SSPM Evaluation Results Application Name, SSPM Evaluation Results Instance Name ,  SSPM Evaluation Results Rule Name, SSPM Evaluation Results Evaluation Status ,  SSPM Evaluation Results Rule Severity , SSPM Evaluation Results MITRE ATT&CK ,SSPM Evaluation Results Domain ,SSPM Evaluation Results Rule Description ,SSPM Evaluation Results Redemptions Steps Link , SSPM Evaluation Results Resource Name |
| 3 | SSPM Evaluation Results Application Name | — |
| 4 | SSPM Evaluation Results Instance Name | — |
| 5 | SSPM Evaluation Results Resource Name | — |
| 6 | SSPM Evaluation Results Rule Severity | — |
| 7 | SSPM Evaluation Results Evaluation Status | — |
| 8 | SSPM Evaluation Results Policy | — |
| 9 | SSPM Evaluation Results MITRE ATT&CK | — |
| 10 | SSPM Evaluation Results Domain | — |

## Expected Results

- Widget data should show :
- 1.Dimensions- Count of Findings,  SSPM Evaluation Results Application Name, SSPM Evaluation Results Instance Name ,  SSPM Evaluation Results Rule Name, SSPM Evaluation Results Evaluation Status ,  SSPM Evaluation Results Rule Severity , SSPM Evaluation Results MITRE ATT&CK ,SSPM Evaluation Results Domain ,SSPM Evaluation Results Rule Description ,SSPM Evaluation Results Redemptions Steps Link , SSPM Evaluation Results Resource Name

## Notes

Migrated from TestRail C2463927. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
