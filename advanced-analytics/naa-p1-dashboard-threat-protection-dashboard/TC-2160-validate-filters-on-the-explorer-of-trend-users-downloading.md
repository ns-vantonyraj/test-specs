---
schema_version: 1
id: TC-2160
title: "Validate Filters on the explorer of Trend: Users Downloading/Uploading Malware\r\nwidget"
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
  - C2462576
  jira: []
---

## Objective

Validate Filters on the explorer of Trend: Users Downloading/Uploading Malware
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
| 2 | Update the values on the filter: | Alerts Event Date |
| 3 | Alerts Event Date | Measures - Alerts #Users |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts Action | — |

## Expected Results

- Widget data should show :
- Alerts Event Date
- Measures - Alerts #Users

## Notes

Migrated from TestRail C2462576. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
