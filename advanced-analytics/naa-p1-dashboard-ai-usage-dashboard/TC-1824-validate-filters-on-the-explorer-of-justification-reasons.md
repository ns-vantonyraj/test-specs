---
schema_version: 1
id: TC-1824
title: 'Validate Filters on the explorer of Justification Reasons

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462006
  jira: []
---

## Objective

Validate Filters on the explorer of Justification Reasons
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
| 2 | Update the values on the filter: | Dimensions - Alerts Justification Reason, Adjusted Justification Reason |
| 3 | Alerts Event Date | Measures - Users |
| 4 | Alerts Action | — |
| 5 | Alerts Alert Type | — |
| 6 | Alerts Policy Name | — |
| 7 | Alerts Application | — |
| 8 | Alerts Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Justification Reason, Adjusted Justification Reason
- Measures - Users

## Notes

Migrated from TestRail C2462006. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
