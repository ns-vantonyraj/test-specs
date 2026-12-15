---
schema_version: 1
id: TC-2062
title: 'Validate Filters on the explorer of Top 5 Unsanctioned Applications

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
  - C2462369
  jira: []
---

## Objective

Validate Filters on the explorer of Top 5 Unsanctioned Applications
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
| 2 | Update the values on the filter: | Dimensions - Page Events Application |
| 3 | Page Events CCL | Measures - Page Events Sum - Bytes Uploaded (GB), Page Events Sum - Bytes Downloaded(GB), Page Events Sum - Total Bytes(GB), |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application
- Measures - Page Events Sum - Bytes Uploaded (GB), Page Events Sum - Bytes Downloaded(GB), Page Events Sum - Total Bytes(GB),

## Notes

Migrated from TestRail C2462369. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
