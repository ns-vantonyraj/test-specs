---
schema_version: 1
id: TC-1866
title: 'Validate Filters on the explorer of Sanctioned vs Unsanctioned Bytes Uploaded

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
  - C2462115
  jira: []
---

## Objective

Validate Filters on the explorer of Sanctioned vs Unsanctioned Bytes Uploaded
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
| 2 | Update the values on the filter: | Dimensions - Page Events Sanctioned(Yes/No) |
| 3 | Page Events Event Date | Measures - Page Events Sum - Bytes Downloaded |
| 4 | Page Events Category | — |
| 5 | Page Events Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Sanctioned(Yes/No)
- Measures - Page Events Sum - Bytes Downloaded

## Notes

Migrated from TestRail C2462115. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Category Summary-dashboard.
