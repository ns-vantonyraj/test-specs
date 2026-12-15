---
schema_version: 1
id: TC-1988
title: "Validate Filters on the explorer of Top 15 Categories by # of Malicious Site Alerts\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Leader-Dashboard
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
  - C2462248
  jira: []
---

## Objective

Validate Filters on the explorer of Top 15 Categories by # of Malicious Site Alerts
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
| 2 | Update the values on the filter: | Dimensions - Alerts Malsite Category, Cloud Storage, Malicious Site, Phish Site, Null |
| 3 | Alerts Alert Type | Measures - Alerts |
| 4 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Malsite Category, Cloud Storage, Malicious Site, Phish Site, Null
- Measures - Alerts

## Notes

Migrated from TestRail C2462248. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Leader-Dashboard.
