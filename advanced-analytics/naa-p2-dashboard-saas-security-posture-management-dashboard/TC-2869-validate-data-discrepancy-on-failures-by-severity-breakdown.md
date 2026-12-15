---
schema_version: 1
id: TC-2869
title: Validate Data Discrepancy on Failures by Severity Breakdown widget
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
  - C2463918
  jira: []
---

## Objective

Validate Data Discrepancy on Failures by Severity Breakdown widget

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
| 3 | Click on Explore Data from here option | 2.Dimensions- SSPM Evaluation Results  Rule Severity |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Failed Findings
- 2.Dimensions- SSPM Evaluation Results  Rule Severity

## Notes

Migrated from TestRail C2463918. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
