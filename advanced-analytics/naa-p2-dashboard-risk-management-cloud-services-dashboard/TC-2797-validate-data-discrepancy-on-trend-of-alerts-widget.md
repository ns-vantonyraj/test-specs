---
schema_version: 1
id: TC-2797
title: 'Validate Data Discrepancy on Trend of # Alerts  widget'
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463846
  jira: []
---

## Objective

Validate Data Discrepancy on Trend of # Alerts  widget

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
| 2 | On the widget click the hamburger button | Measures - Alerts #Alerts, #Policy Alerts ,#Malicious Sites, #Malware Alerts , #Anomaly Alerts,#DLP Alerts |
| 3 | Click on Explore Data from here option | 2.Dimensions -  Alert Events Week |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Alerts, #Policy Alerts ,#Malicious Sites, #Malware Alerts , #Anomaly Alerts,#DLP Alerts
- 2.Dimensions -  Alert Events Week

## Notes

Migrated from TestRail C2463846. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
