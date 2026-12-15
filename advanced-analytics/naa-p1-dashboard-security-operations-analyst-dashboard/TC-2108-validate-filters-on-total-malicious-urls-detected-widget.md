---
schema_version: 1
id: TC-2108
title: "Validate Filters on Total malicious URLs detected\r\nwidget"
product: Advanced Analytics
feature: NAA P1 Dashboard Security Operations Analyst_Dashboard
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
  - C2462415
  jira: []
---

## Objective

Validate Filters on Total malicious URLs detected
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
| 2 | Update the values on the filter: | Measures - URLs |
| 3 | Alerts Event Date | — |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Measures - URLs

## Notes

Migrated from TestRail C2462415. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
