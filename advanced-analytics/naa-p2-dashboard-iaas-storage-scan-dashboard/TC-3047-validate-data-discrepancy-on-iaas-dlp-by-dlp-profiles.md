---
schema_version: 1
id: TC-3047
title: 'Validate Data Discrepancy on IaaS DLP by DLP Profiles, Applications, Instance IDs, Buckets, and
  # Objects widget'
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
  - C2464097
  jira: []
---

## Objective

Validate Data Discrepancy on IaaS DLP by DLP Profiles, Applications, Instance IDs, Buckets, and # Objects widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts DLP Profile, Alerts Application, Alerts Application Instance ID, Alerts File Path |
| 3 | Click on Explore Data from here option | Measures - Alerts #Objects |
| 4 | Validate data | Calculations- Bucket |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Profile, Alerts Application, Alerts Application Instance ID, Alerts File Path
- Measures - Alerts #Objects
- Calculations- Bucket

## Notes

Migrated from TestRail C2464097. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
