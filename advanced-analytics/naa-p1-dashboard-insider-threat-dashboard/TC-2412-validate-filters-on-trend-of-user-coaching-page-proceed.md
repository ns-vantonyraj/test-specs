---
schema_version: 1
id: TC-2412
title: Validate Filters on Trend of User Coaching Page Proceed Responses widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462838
  jira: []
---

## Objective

Validate Filters on Trend of User Coaching Page Proceed Responses widget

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
| 2 | Update the values on the filter: | Dimensions - Event Date |
| 3 | Álerts Event Date Required | Measures - Alerts |
| 4 | Álerts Action | — |

## Expected Results

- Widget data should show :
- Dimensions - Event Date
- Measures - Alerts

## Notes

Migrated from TestRail C2462838. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
