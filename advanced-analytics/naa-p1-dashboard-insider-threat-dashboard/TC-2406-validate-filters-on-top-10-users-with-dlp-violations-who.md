---
schema_version: 1
id: TC-2406
title: Validate Filters on Top 10 Users With DLP Violations Who Chose to Proceed widget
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
  - C2462832
  jira: []
---

## Objective

Validate Filters on Top 10 Users With DLP Violations Who Chose to Proceed widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Dimensions - User |
| 3 | — | Measures - Proceed Alerts, DLP Alerts, Total Alerts, Greater than 0 alerts |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Proceed Alerts, DLP Alerts, Total Alerts, Greater than 0 alerts

## Notes

Migrated from TestRail C2462832. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
