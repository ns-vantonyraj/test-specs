---
schema_version: 1
id: TC-2064
title: 'Validate Filters on the explorer of Top 5 Categories by # of Unsanctioned Risky Applications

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
  - C2462371
  jira: []
---

## Objective

Validate Filters on the explorer of Top 5 Categories by # of Unsanctioned Risky Applications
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
| 2 | Update the values on the filter: | Dimensions - Page Events CCL, Medium TOtal |
| 3 | Page Events CCL | Measures - Page Events Sum - Total Bytes |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events CCL, Medium TOtal
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462371. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
