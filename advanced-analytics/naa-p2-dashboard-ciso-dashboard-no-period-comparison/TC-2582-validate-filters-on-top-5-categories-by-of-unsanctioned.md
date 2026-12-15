---
schema_version: 1
id: TC-2582
title: 'Validate Filters on Top 5 Categories by # of Unsanctioned Risky Applications

  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard - No Period Comparison dashboard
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
  - C2463631
  jira: []
---

## Objective

Validate Filters on Top 5 Categories by # of Unsanctioned Risky Applications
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
| 2 | Update the values on the filter: | Measures - Page Events Sum - Total Bytes |
| 3 | Page Events CCL | Dimensions- Page Events CCL , Page Events Category |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum - Total Bytes
- Dimensions- Page Events CCL , Page Events Category

## Notes

Migrated from TestRail C2463631. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
