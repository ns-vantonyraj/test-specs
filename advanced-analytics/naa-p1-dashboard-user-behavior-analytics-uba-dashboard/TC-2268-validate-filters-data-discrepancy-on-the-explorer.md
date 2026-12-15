---
schema_version: 1
id: TC-2268
title: 'Validate Filters Data Discrepancy on the explorer of # Applications with UBA Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard User Behavior Analytics (UBA) Dashboard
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
  - C2462692
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of # Applications with UBA Alerts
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
| 2 | Update the values on the filter: | Measures - Alerts #Applications |
| 3 | Álerts Alert Type | — |
| 4 | Álerts Event Date | — |
| 5 | Álerts User | — |
| 6 | Álerts Application | — |
| 7 | Álerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Measures - Alerts #Applications

## Notes

Migrated from TestRail C2462692. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > User Behavior Analytics (UBA) Dashboard.
