---
schema_version: 1
id: TC-3078
title: "Validate Filters on  IaaS Alerts Heat Map - Accounts x Resource Category\n widget"
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS CSA Dashboard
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
  - C2464128
  jira: []
---

## Objective

Validate Filters on  IaaS Alerts Heat Map - Accounts x Resource Category
 widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts CSA Resource Category |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Application | — |
| 6 | Alerts Application Instance ID | — |
| 7 | Alerts Application Instance Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Resource Category
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464128. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
