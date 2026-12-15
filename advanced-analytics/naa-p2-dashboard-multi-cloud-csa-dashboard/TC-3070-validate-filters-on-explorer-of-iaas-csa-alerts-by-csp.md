---
schema_version: 1
id: TC-3070
title: "Validate Filters on explorer of  IaaS CSA Alerts by CSP  \nwidget"
product: Advanced Analytics
feature: NAA P2 Dashboard Multi Cloud CSA Dashboard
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
  - C2464120
  jira: []
---

## Objective

Validate Filters on explorer of  IaaS CSA Alerts by CSP  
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
| 2 | Update the values on the filter: | Dimensions - Alerts Application |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Application | — |
| 5 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Application
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464120. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Multi Cloud CSA Dashboard.
