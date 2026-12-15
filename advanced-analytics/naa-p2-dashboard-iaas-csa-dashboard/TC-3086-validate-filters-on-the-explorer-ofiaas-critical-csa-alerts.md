---
schema_version: 1
id: TC-3086
title: Validate Filters on the explorer ofIaaS Critical CSA Alerts by Account (Top 10)  Widget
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
  - C2464136
  jira: []
---

## Objective

Validate Filters on the explorer ofIaaS Critical CSA Alerts by Account (Top 10)  Widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts CSA Account Name |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Application | — |
| 6 | Alerts CSA Severity | — |
| 7 | Alerts Application Instance ID | — |
| 8 | Alerts Application Instance Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts CSA Account Name
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464136. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS CSA Dashboard.
