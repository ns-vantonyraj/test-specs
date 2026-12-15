---
schema_version: 1
id: TC-2965
title: Validate Data Discrepancy onPosture Findings widget
product: Advanced Analytics
feature: NAA P2 Dashboard SaaS Security Posture Management - Compliance Dashboard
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
  - C2464014
  jira: []
---

## Objective

Validate Data Discrepancy onPosture Findings widget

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
| 2 | On the widget click the hamburger button | Dimensions - SSPM Evaluation Results Application Name,SSPM Evaluation Results Instance Name, SSPM Evaluation Results Rule Name, SSPM Evaluation Results Compliance Sections, SSPM Evaluation Results Compliance Control, SSPM Evaluation Results Evaluation Status, SSPM Evaluation Results Rule Severity |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - SSPM Evaluation Results Application Name,SSPM Evaluation Results Instance Name, SSPM Evaluation Results Rule Name, SSPM Evaluation Results Compliance Sections, SSPM Evaluation Results Compliance Control, SSPM Evaluation Results Evaluation Status, SSPM Evaluation Results Rule Severity

## Notes

Migrated from TestRail C2464014. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
