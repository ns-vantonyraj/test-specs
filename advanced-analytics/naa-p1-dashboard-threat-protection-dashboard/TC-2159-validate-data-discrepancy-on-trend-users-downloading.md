---
schema_version: 1
id: TC-2159
title: 'Validate Data Discrepancy on Trend: Users Downloading/Uploading Malware

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462575
  jira: []
---

## Objective

Validate Data Discrepancy on Trend: Users Downloading/Uploading Malware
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Alerts Event Date |
| 3 | Click on Explore Data from here option | Measures - Alerts #Users |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Alerts Event Date
- Measures - Alerts #Users

## Notes

Migrated from TestRail C2462575. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
