---
schema_version: 1
id: TC-1878
title: 'Validate Filters on the explorer of Trend of Risky Cloud Applications &amp; Bytes

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Category Summary-dashboard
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
  - C2462127
  jira: []
---

## Objective

Validate Filters on the explorer of Trend of Risky Cloud Applications &amp; Bytes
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
| 2 | Update the values on the filter: | Dimensions - Page Events Event Week |
| 3 | Page Events Event Date | Measures - Risky Applications, Page Events Sum- Total Bytes, Risky Bytes |
| 4 | Page Events Category | — |
| 5 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Event Week
- Measures - Risky Applications, Page Events Sum- Total Bytes, Risky Bytes

## Notes

Migrated from TestRail C2462127. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
