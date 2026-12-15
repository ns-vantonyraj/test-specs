---
schema_version: 1
id: TC-2871
title: Validate Data Discrepancy on Compliance Failure by Severity widget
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
  - C2463920
  jira: []
---

## Objective

Validate Data Discrepancy on Compliance Failure by Severity widget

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
| 2 | On the widget click the hamburger button | Measures - Failed Findings |
| 3 | Click on Explore Data from here option | 2.Dimensions- SSPM Evaluation Results  Rule Severity ,Compliance Standard |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Failed Findings
- 2.Dimensions- SSPM Evaluation Results  Rule Severity ,Compliance Standard

## Notes

Migrated from TestRail C2463920. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
