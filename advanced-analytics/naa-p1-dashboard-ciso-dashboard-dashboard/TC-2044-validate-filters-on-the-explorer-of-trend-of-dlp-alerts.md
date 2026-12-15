---
schema_version: 1
id: TC-2044
title: 'Validate Filters on the explorer of Trend of # DLP Alerts (past 90 days)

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
  - C2462351
  jira: []
---

## Objective

Validate Filters on the explorer of Trend of # DLP Alerts (past 90 days)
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
| 2 | Update the values on the filter: | Dimensions - Alerts Access Method, Add On, API Connector, CLient , Reverse Proxy , Null |
| 3 | Alerts Event Date | Measures - Alerts |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Access Method, Add On, API Connector, CLient , Reverse Proxy , Null
- Measures - Alerts

## Notes

Migrated from TestRail C2462351. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
