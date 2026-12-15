---
schema_version: 1
id: TC-2180
title: 'Validate Filters on the explorer of Top 10 Users with Malware in Managed Apps

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462596
  jira: []
---

## Objective

Validate Filters on the explorer of Top 10 Users with Malware in Managed Apps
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
| 2 | Update the values on the filter: | Dimensions: Alerts User |
| 3 | Alerts Event Date | Measures : Alerts #Alerts |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts Malware File MD5 | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts User
- Measures : Alerts #Alerts

## Notes

Migrated from TestRail C2462596. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
