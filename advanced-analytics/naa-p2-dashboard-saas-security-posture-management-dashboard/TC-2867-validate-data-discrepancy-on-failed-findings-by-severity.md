---
schema_version: 1
id: TC-2867
title: Validate Data Discrepancy on Failed Findings by Severity  widget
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
  - C2463916
  jira: []
---

## Objective

Validate Data Discrepancy on Failed Findings by Severity  widget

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
| 4 | Validate data | 3.Calculations- Severity Sort |

## Expected Results

- Widget data should show :
- Measures - Failed Findings
- 2.Dimensions- SSPM Evaluation Results  Rule Severity
- 3.Calculations- Severity Sort

## Notes

Migrated from TestRail C2463916. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management Dashboard.
