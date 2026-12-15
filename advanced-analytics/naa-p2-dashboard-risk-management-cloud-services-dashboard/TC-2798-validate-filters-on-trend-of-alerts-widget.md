---
schema_version: 1
id: TC-2798
title: 'Validate Filters on  Trend of # Alerts widget'
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463847
  jira: []
---

## Objective

Validate Filters on  Trend of # Alerts widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures - Alerts #Alerts, #Policy Alerts ,#Malicious Sites, #Malware Alerts , #Anomaly Alerts,#DLP Alerts |
| 3 | — | 2.Dimensions -  Alert Events Week |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts, #Policy Alerts ,#Malicious Sites, #Malware Alerts , #Anomaly Alerts,#DLP Alerts
- 2.Dimensions -  Alert Events Week

## Notes

Migrated from TestRail C2463847. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
