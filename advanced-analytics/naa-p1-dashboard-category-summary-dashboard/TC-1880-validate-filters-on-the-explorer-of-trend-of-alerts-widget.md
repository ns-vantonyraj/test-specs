---
schema_version: 1
id: TC-1880
title: 'Validate Filters on the explorer of Trend of Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462129
  jira: []
---

## Objective

Validate Filters on the explorer of Trend of Alerts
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
| 2 | Update the values on the filter: | Dimensions - Alerts Event Event Week |
| 3 | Alerts Event Date | Measures - Alerts #Alerts, Policy #Alerts, Malicious Sites, Malware Alerts, Anomaly Alerts, DLP Alerts |
| 4 | Alerts Application | — |
| 5 | Alerts Category | — |
| 6 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Event Event Week
- Measures - Alerts #Alerts, Policy #Alerts, Malicious Sites, Malware Alerts, Anomaly Alerts, DLP Alerts

## Notes

Migrated from TestRail C2462129. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
