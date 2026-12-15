---
schema_version: 1
id: TC-2050
title: 'Validate Filters on the explorer of Malicious Site Alerts this period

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
  - C2462357
  jira: []
---

## Objective

Validate Filters on the explorer of Malicious Site Alerts this period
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
| 2 | Update the values on the filter: | Dimensions - Period Name |
| 3 | Alerts Alert Type | Measures - Alerts |
| 4 | Alerts Event Date | Calculations - Refernce Period, Difference, Previous Period |
| 5 | Period Over Period Reference Date | — |
| 6 | Period Over Period Timeframe | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Name
- Measures - Alerts
- Calculations - Refernce Period, Difference, Previous Period

## Notes

Migrated from TestRail C2462357. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
