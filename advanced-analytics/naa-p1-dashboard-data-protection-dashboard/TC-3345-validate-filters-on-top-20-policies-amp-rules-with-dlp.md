---
schema_version: 1
id: TC-3345
title: 'Validate Filters on Top 20 Policies &amp; Rules with DLP Violations

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464710
  jira: []
---

## Objective

Validate Filters on Top 20 Policies &amp; Rules with DLP Violations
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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Action |
| 3 | Alerts Alert Type | Measures - Alerts #Alerts, Alerts #Objects |
| 4 | Alerts Event Date | — |
| 5 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Action
- Measures - Alerts #Alerts, Alerts #Objects

## Notes

Migrated from TestRail C2464710. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
