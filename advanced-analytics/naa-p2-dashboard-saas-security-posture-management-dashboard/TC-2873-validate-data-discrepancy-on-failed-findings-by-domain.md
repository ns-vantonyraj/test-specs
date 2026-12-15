---
schema_version: 1
id: TC-2873
title: 'Validate Data Discrepancy on #Failed Findings by Domain  widget'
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
  - C2463922
  jira: []
---

## Objective

Validate Data Discrepancy on #Failed Findings by Domain  widget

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
| 2 | On the widget click the hamburger button | Measures - SSPM Evaluation Results #Failed Findings |
| 3 | Click on Explore Data from here option | 2.Dimensions- SSPM Evaluation Results  Domain , SSPM Evaluation Results Application Name |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - SSPM Evaluation Results #Failed Findings
- 2.Dimensions- SSPM Evaluation Results  Domain , SSPM Evaluation Results Application Name

## Notes

Migrated from TestRail C2463922. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
