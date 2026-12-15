---
schema_version: 1
id: TC-2092
title: Validate Filters on the explorer of Top Application Activities widget
product: Advanced Analytics
feature: NAA P1 Dashboard Application Activity Summary_Dashboard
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
  - C2462399
  jira: []
---

## Objective

Validate Filters on the explorer of Top Application Activities widget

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
| 2 | Update the values on the filter: | Dimension - Activity |
| 3 | Application Events Activity | Measures - Events, Sum-File Size |
| 4 | Application Events Action | — |
| 5 | Application Events Events Date | — |
| 6 | Application Events Application | — |
| 7 | Application Events Sanctioned (Yes / No) | — |
| 8 | Application Events Organization Unit Level1 | — |

## Expected Results

- Widget data should show :
- Dimension - Activity
- Measures - Events, Sum-File Size

## Notes

Migrated from TestRail C2462399. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Application Activity Summary_Dashboard.
