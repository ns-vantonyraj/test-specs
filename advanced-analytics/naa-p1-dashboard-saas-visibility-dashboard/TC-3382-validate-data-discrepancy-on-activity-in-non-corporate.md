---
schema_version: 1
id: TC-3382
title: Validate Data Discrepancy on Activity in Non-Corporate Instances widget
product: Advanced Analytics
feature: NAA P1 Dashboard SaaS Visibility Dashboard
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
  - C2464778
  jira: []
---

## Objective

Validate Data Discrepancy on Activity in Non-Corporate Instances widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | "Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Ápplication Events Application, Ápplication Events Application Instance ID |
| 3 | Click on Explore Data from here option | Measures - Ápplication Events #Events |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Ápplication Events Application, Ápplication Events Application Instance ID
- Measures - Ápplication Events #Events

## Notes

Migrated from TestRail C2464778. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
