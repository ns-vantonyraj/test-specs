---
schema_version: 1
id: TC-2580
title: 'Validate Filters on Top 5 Unsanctioned Applications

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
  - C2463629
  jira: []
---

## Objective

Validate Filters on Top 5 Unsanctioned Applications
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
| 2 | Update the values on the filter: | Measures - Page Events Application |
| 3 | Page Events CCL | Dimensions- Page Events Sum - Bytes Uploaded ,Page Events Sum- Bytes Downloaded ,Page Events Sum - Total Bytes (GB) |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Application
- Dimensions- Page Events Sum - Bytes Uploaded ,Page Events Sum- Bytes Downloaded ,Page Events Sum - Total Bytes (GB)

## Notes

Migrated from TestRail C2463629. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard - No Period Comparison dashboard.
