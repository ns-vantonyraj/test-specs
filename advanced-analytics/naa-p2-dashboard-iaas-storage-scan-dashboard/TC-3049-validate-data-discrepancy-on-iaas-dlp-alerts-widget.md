---
schema_version: 1
id: TC-3049
title: Validate Data Discrepancy on IaaS - DLP Alerts widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS Storage Scan Dashboard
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
  - C2464099
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS - DLP Alerts widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Event Date, Alerts Alert Name, Alerts Alert Type, Alerts Scan Type, Alerts Application, Alerts Application Instance ID,Alerts DLP Profile,Alerts DLP Rule, Alerts DLP Rule Count,Alerts DLP Rule Severity, Alerts Exposure, Alerts File Path , Alerts File Type, Alerts MD5, Alerts Owner, Alerts Access Method, Alerts Activity, Alerts Objects Name, Alerts Objects Type, Alerts Policy Name, Alerts Action |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Event Date, Alerts Alert Name, Alerts Alert Type, Alerts Scan Type, Alerts Application, Alerts Application Instance ID,Alerts DLP Profile,Alerts DLP Rule, Alerts DLP Rule Count,Alerts DLP Rule Severity, Alerts Exposure, Alerts File Path , Alerts File Type, Alerts MD5, Alerts Owner, Alerts Access Method, Alerts Activity, Alerts Objects Name, Alerts Objects Type, Alerts Policy Name, Alerts Action

## Notes

Migrated from TestRail C2464099. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
