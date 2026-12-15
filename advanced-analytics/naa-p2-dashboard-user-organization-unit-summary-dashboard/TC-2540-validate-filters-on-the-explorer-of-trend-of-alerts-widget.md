---
schema_version: 1
id: TC-2540
title: Validate Filters on the explorer of Trend of Alerts widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463589
  jira: []
---

## Objective

Validate Filters on the explorer of Trend of Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Event Week |
| 3 | Page Events Event Date | Measures -  Alerts #Alerts, #Policy Alerts, #Malicious Sites, #Malware Alerts, #Anomaly Alerts, #DLP Alerts |
| 4 | Page Events User | — |
| 5 | Page Events User Group | — |
| 6 | Page Events Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Event Week
- Measures -  Alerts #Alerts, #Policy Alerts, #Malicious Sites, #Malware Alerts, #Anomaly Alerts, #DLP Alerts

## Notes

Migrated from TestRail C2463589. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
