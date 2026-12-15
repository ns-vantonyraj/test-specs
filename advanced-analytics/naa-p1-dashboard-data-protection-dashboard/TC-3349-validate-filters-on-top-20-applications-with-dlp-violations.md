---
schema_version: 1
id: TC-3349
title: 'Validate Filters on Top 20 Applications With DLP Violations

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
  - C2464714
  jira: []
---

## Objective

Validate Filters on Top 20 Applications With DLP Violations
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
| 2 | Update the values on the filter: | Dimensions - Alerts Applications |
| 3 | Alerts Alert Type | Measures - Alerts #Alerts, Alerts #Objects |
| 4 | Alerts Sanctioned (Yes / No) | — |
| 5 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Applications
- Measures - Alerts #Alerts, Alerts #Objects

## Notes

Migrated from TestRail C2464714. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
