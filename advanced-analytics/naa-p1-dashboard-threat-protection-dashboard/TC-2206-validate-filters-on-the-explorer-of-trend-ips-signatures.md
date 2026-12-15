---
schema_version: 1
id: TC-2206
title: 'Validate Filters on the explorer of Trend: IPS Signatures Matched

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
  - C2462622
  jira: []
---

## Objective

Validate Filters on the explorer of Trend: IPS Signatures Matched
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
| 2 | Update the values on the filter: | Dimensions: Alerts Event Date |
| 3 | Alerts Event Date | Measures : Distinct CTEP Signature |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Signature ID | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Event Date
- Measures : Distinct CTEP Signature

## Notes

Migrated from TestRail C2462622. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
