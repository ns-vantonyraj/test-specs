---
schema_version: 1
id: TC-3061
title: Validate Data Discrepancy on IaaS - Public Buckets w/ DLP widget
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
  - C2464111
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS - Public Buckets w/ DLP widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Object Name, Alerts CSA Rule Name, Alerts DLP Profile, Alerts DLP Rule, Alerts Application Instance ID, Alerts File Path, Alerts CSA Region Name |
| 3 | Click on Explore Data from here option | Calculations- Bucket, CSA Rule |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Object Name, Alerts CSA Rule Name, Alerts DLP Profile, Alerts DLP Rule, Alerts Application Instance ID, Alerts File Path, Alerts CSA Region Name
- Calculations- Bucket, CSA Rule

## Notes

Migrated from TestRail C2464111. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
