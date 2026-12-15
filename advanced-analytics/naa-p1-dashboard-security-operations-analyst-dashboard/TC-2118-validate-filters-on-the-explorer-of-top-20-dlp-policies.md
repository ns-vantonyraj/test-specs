---
schema_version: 1
id: TC-2118
title: 'Validate Filters on the explorer of Top 20 DLP Policies Violated

  widget'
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
  - C2462425
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 DLP Policies Violated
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
| 2 | Update the values on the filter: | 1,Dimensions: Alerts Policy Name, Alerts Action |
| 3 | Alerts Event Date | Measures - Alerts |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- 1,Dimensions: Alerts Policy Name, Alerts Action
- Measures - Alerts

## Notes

Migrated from TestRail C2462425. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Operations Analyst_Dashboard.
