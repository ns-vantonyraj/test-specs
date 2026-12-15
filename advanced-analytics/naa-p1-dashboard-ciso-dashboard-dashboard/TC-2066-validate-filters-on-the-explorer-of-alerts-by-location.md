---
schema_version: 1
id: TC-2066
title: 'Validate Filters on the explorer of Alerts by Location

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
  - C2462373
  jira: []
---

## Objective

Validate Filters on the explorer of Alerts by Location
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
| 2 | Update the values on the filter: | Dimensions - Alerts Source City, Alerts Source Location |
| 3 | Alerts Source City | Measures - Alerts |
| 4 | Alerts Sum - Total Bytes | — |
| 5 | Alerts Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Source City, Alerts Source Location
- Measures - Alerts

## Notes

Migrated from TestRail C2462373. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
