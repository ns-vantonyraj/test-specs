---
schema_version: 1
id: TC-2767
title: Validate Data Discrepancy on % of Unmanaged vs. Managed Apps   widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463816
  jira: []
---

## Objective

Validate Data Discrepancy on % of Unmanaged vs. Managed Apps   widget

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
| 2 | On the widget click the hamburger button | Measures -  Possible Corporate Instances,Application Events #Instances ,Tagged Corporate Instances |
| 3 | Click on Explore Data from here option | Calculations -   Letter Grade ,% of Completed Tagging |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures -  Possible Corporate Instances,Application Events #Instances ,Tagged Corporate Instances
- Calculations -   Letter Grade ,% of Completed Tagging

## Notes

Migrated from TestRail C2463816. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
