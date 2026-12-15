---
schema_version: 1
id: TC-1827
title: 'Validate Data Discrepancy on AI Transactions Trend (Transactions Data)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462009
  jira: []
---

## Objective

Validate Data Discrepancy on AI Transactions Trend (Transactions Data)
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null |
| 3 | Click on Explore Data from here option | Measures - Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Malware Type, Malware, Trojan, Virus, Null
- Measures - Alerts

## Notes

Migrated from TestRail C2462009. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
