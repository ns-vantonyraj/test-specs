---
schema_version: 1
id: TC-2961
title: 'Validate Data Discrepancy on Total #Passed Findings Widget'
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
  - C2464010
  jira: []
---

## Objective

Validate Data Discrepancy on Total #Passed Findings Widget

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
| 2 | On the widget click the hamburger button | Measures -  Total Findings |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Total Findings

## Notes

Migrated from TestRail C2464010. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > SaaS Security Posture Management - Compliance Dashboard.
