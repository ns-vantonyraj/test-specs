---
schema_version: 1
id: TC-2487
title: Validate Data Discrepancy on DLP Policy Alerts by Severity widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462913
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Policy Alerts by Severity widget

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
| 2 | On the widget click the hamburger button | Dimensions - DLP Rule Severity, Custom sort severity                                2. Measures - Alerts |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - DLP Rule Severity, Custom sort severity                                2. Measures - Alerts

## Notes

Migrated from TestRail C2462913. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
