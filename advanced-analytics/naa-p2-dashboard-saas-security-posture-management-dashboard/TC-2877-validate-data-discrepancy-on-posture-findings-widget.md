---
schema_version: 1
id: TC-2877
title: Validate Data Discrepancy on Posture Findings widget
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2463926
  jira: []
---

## Objective

Validate Data Discrepancy on Posture Findings widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | 1.Dimensions- Count of Findings,  SSPM Evaluation Results Application Name, SSPM Evaluation Results Instance Name ,  SSPM Evaluation Results Rule Name, SSPM Evaluation Results Evaluation Status ,  SSPM Evaluation Results Rule Severity , SSPM Evaluation Results MITRE ATT&CK ,SSPM Evaluation Results Domain ,SSPM Evaluation Results Rule Description ,SSPM Evaluation Results Redemptions Steps Link , SSPM Evaluation Results Resource Name |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- 1.Dimensions- Count of Findings,  SSPM Evaluation Results Application Name, SSPM Evaluation Results Instance Name ,  SSPM Evaluation Results Rule Name, SSPM Evaluation Results Evaluation Status ,  SSPM Evaluation Results Rule Severity , SSPM Evaluation Results MITRE ATT&CK ,SSPM Evaluation Results Domain ,SSPM Evaluation Results Rule Description ,SSPM Evaluation Results Redemptions Steps Link , SSPM Evaluation Results Resource Name

## Notes

Migrated from TestRail C2463926. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
