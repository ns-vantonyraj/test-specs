---
schema_version: 1
id: TC-2440
title: Validate Filters on Trend of Compromised Credentials Alerts Widget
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
  - C2462866
  jira: []
---

## Objective

Validate Filters on Trend of Compromised Credentials Alerts Widget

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
| 2 | Update the values on the filter: | Dimensions - End Date |
| 3 | Álerts Event Date Required | Measures - Alerts |
| 4 | Álerts Alert Name | — |
| 5 | Álerts User Group | — |
| 6 | Álerts User | — |
| 7 | Álerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - End Date
- Measures - Alerts

## Notes

Migrated from TestRail C2462866. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
