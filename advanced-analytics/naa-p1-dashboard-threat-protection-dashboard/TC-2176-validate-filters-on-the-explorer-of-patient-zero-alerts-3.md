---
schema_version: 1
id: TC-2176
title: "Validate Filters on the explorer of Patient Zero Alerts 3 \nwidget"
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
  - C2462592
  jira: []
---

## Objective

Validate Filters on the explorer of Patient Zero Alerts 3 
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
| 2 | Update the values on the filter: | Dimensions: Alerts Malware File MD5,Alerts Users, Alerts Hostname, Alerts File Type, Alerts Access Method, Alerts Action |
| 3 | Alerts Event Date | Measures - Names |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts Alert Name | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Malware File MD5,Alerts Users, Alerts Hostname, Alerts File Type, Alerts Access Method, Alerts Action
- Measures - Names

## Notes

Migrated from TestRail C2462592. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
