---
schema_version: 1
id: TC-2405
title: Validate Data Discrepancy on Top 10 Users With DLP Violations Who Chose to Proceed widget
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462831
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Users With DLP Violations Who Chose to Proceed widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - User |
| 3 | Click on Explore Data from here option | Measures - Proceed Alerts, DLP Alerts, Total Alerts, Greater than 0 alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - User
- Measures - Proceed Alerts, DLP Alerts, Total Alerts, Greater than 0 alerts

## Notes

Migrated from TestRail C2462831. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
