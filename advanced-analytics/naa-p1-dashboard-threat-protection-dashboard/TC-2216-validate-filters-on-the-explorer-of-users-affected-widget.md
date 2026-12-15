---
schema_version: 1
id: TC-2216
title: "Validate Filters on the explorer of Users Affected\r\nwidget"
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
  - C2462632
  jira: []
---

## Objective

Validate Filters on the explorer of Users Affected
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
| 2 | Update the values on the filter: | Measures : Distinct Users |
| 3 | Alerts Event Date | — |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Signature ID | — |

## Expected Results

- Widget data should show :
- Measures : Distinct Users

## Notes

Migrated from TestRail C2462632. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
