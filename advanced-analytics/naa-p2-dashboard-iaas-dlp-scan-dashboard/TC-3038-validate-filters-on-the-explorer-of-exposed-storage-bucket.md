---
schema_version: 1
id: TC-3038
title: Validate Filters on the explorer of Exposed Storage Bucket Subtotal Chart widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS DLP Scan Dashboard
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
  - C2464088
  jira: []
---

## Objective

Validate Filters on the explorer of Exposed Storage Bucket Subtotal Chart widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application |
| 3 | Alerts Event Date | Measures -  Alerts #objects |
| 4 | Alerts CSA Resource Category | — |
| 5 | Alerts Application | — |
| 6 | Alerts Access Method | — |
| 7 | Alerts Object Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Asset Tags, Alerts CSA Account Name, Alerts Object Name, Alerts Application
- Measures -  Alerts #objects

## Notes

Migrated from TestRail C2464088. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
