---
schema_version: 1
id: TC-2688
title: Validate Filters on Top 5 Unsanctioned Applications  widget
product: Advanced Analytics
feature: NAA P2 Dashboard CISO Dashboard with Top OUs Dashboard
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
  - C2463737
  jira: []
---

## Objective

Validate Filters on Top 5 Unsanctioned Applications  widget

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
| 2 | Update the values on the filter: | Measures - Page Events Sum- Bytes Uploaded (GB) , Page Events Sum - Bytes Downloaded (GB) ,Page Events Sum - Total Bytes (GB) |
| 3 | Page Events CCL | Dimensions - Page Events Application |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Page Events Sum- Bytes Uploaded (GB) , Page Events Sum - Bytes Downloaded (GB) ,Page Events Sum - Total Bytes (GB)
- Dimensions - Page Events Application

## Notes

Migrated from TestRail C2463737. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > CISO Dashboard with Top OUs Dashboard.
