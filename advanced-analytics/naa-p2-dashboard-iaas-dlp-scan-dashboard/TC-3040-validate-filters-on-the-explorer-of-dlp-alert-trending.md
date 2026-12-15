---
schema_version: 1
id: TC-3040
title: 'Validate Filters on the explorer of  DLP Alert Trending by #Objects widget'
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
  - C2464090
  jira: []
---

## Objective

Validate Filters on the explorer of  DLP Alert Trending by #Objects widget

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
| 2 | Update the values on the filter: | Dimensions - Alert Event Week, Alerts Alert Name |
| 3 | Alerts Event Date | Measures - Alerts #Alerts, Alerts #objects |
| 4 | Alerts Application | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Access Method | — |
| 7 | Alerts Object Name | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Event Week, Alerts Alert Name
- Measures - Alerts #Alerts, Alerts #objects

## Notes

Migrated from TestRail C2464090. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
