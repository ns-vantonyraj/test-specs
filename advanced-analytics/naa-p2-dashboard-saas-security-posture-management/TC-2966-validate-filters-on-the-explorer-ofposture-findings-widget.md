---
schema_version: 1
id: TC-2966
title: Validate Filters on the explorer ofPosture Findings widget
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
  - C2464015
  jira: []
---

## Objective

Validate Filters on the explorer ofPosture Findings widget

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
| 2 | Update the values on the filter: | Dimensions - SSPM Evaluation Results Application Name,SSPM Evaluation Results Instance Name, SSPM Evaluation Results Rule Name, SSPM Evaluation Results Compliance Sections, SSPM Evaluation Results Compliance Control, SSPM Evaluation Results Evaluation Status, SSPM Evaluation Results Rule Severity |
| 3 | SSPM Evaluation Results Compliance Standard | — |
| 4 | SSPM Evaluation Results Application Name | — |
| 5 | SSPM Evaluation Results Instance Name | — |
| 6 | SSPM Evaluation Results Resource Name | — |
| 7 | SSPM Evaluation Results Rule Severity | — |
| 8 | SSPM Evaluation Results Evaluation Status | — |
| 9 | SSPM Evaluation Results Policy | — |

## Expected Results

- Widget data should show :
- Dimensions - SSPM Evaluation Results Application Name,SSPM Evaluation Results Instance Name, SSPM Evaluation Results Rule Name, SSPM Evaluation Results Compliance Sections, SSPM Evaluation Results Compliance Control, SSPM Evaluation Results Evaluation Status, SSPM Evaluation Results Rule Severity

## Notes

Migrated from TestRail C2464015. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
