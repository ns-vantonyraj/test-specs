---
schema_version: 1
id: TC-2186
title: 'Validate Filters on the explorer of Malicious Sites Blocked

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
  - C2462602
  jira: []
---

## Objective

Validate Filters on the explorer of Malicious Sites Blocked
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
| 2 | Update the values on the filter: | Measures : Alerts #Alerts |
| 3 | Alerts Event Date | — |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Action | — |

## Expected Results

- Widget data should show :
- Measures : Alerts #Alerts

## Notes

Migrated from TestRail C2462602. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
