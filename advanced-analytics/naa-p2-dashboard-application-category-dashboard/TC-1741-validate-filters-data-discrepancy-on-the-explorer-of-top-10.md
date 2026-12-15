---
schema_version: 1
id: TC-1741
title: "Validate Filters Data Discrepancy  on the explorer of Top 10 Policies by # Alerts\n widget"
product: Advanced Analytics
feature: NAA P2 Dashboard Application Category Dashboard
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
  - C2457934
  jira: []
---

## Objective

Validate Filters Data Discrepancy  on the explorer of Top 10 Policies by # Alerts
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
| 2 | Update the values on the filter: | Dimensions - Alerts Policy Name |
| 3 | Event Date: Last 90 Days | Measures - Alerts Sum - DLP Rule Count, Alerts Applications, Alerts Alerts |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name
- Measures - Alerts Sum - DLP Rule Count, Alerts Applications, Alerts Alerts

## Notes

Migrated from TestRail C2457934. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
