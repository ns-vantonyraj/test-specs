---
schema_version: 1
id: TC-2038
title: 'Validate Filters on Trend of Threats &amp; Adoption (past 12 weeks)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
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
  - C2462345
  jira: []
---

## Objective

Validate Filters on Trend of Threats &amp; Adoption (past 12 weeks)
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
| 2 | Update the values on the filter: | Dimensions- Alerts Event Week |
| 3 | Alerts Event Week | Measures - Alerts, Policies, Page Events Users, Page Events Applications |
| 4 | Page Events Event Week | — |

## Expected Results

- Widget data should show :
- Dimensions- Alerts Event Week
- Measures - Alerts, Policies, Page Events Users, Page Events Applications

## Notes

Migrated from TestRail C2462345. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
