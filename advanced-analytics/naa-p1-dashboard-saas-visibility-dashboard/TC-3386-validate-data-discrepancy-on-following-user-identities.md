---
schema_version: 1
id: TC-3386
title: Validate Data Discrepancy on Following User Identities widget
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
  - C2464782
  jira: []
---

## Objective

Validate Data Discrepancy on Following User Identities widget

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
| 2 | On the widget click the hamburger button | Dimensions - Ápplication Events User, Ápplication Events From User, Ápplication Events Activity, Ápplication Events Application Instance ID, Ápplication Events Application |
| 3 | Click on Explore Data from here option | Measures - Ápplication Events #Events |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Ápplication Events User, Ápplication Events From User, Ápplication Events Activity, Ápplication Events Application Instance ID, Ápplication Events Application
- Measures - Ápplication Events #Events

## Notes

Migrated from TestRail C2464782. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SaaS Visibility Dashboard.
