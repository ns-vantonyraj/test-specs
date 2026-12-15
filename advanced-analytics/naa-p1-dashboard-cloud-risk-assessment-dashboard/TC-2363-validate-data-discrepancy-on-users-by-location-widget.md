---
schema_version: 1
id: TC-2363
title: Validate Data Discrepancy on Users by Location widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462788
  jira: []
---

## Objective

Validate Data Discrepancy on Users by Location widget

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
| 2 | On the widget click the hamburger button | Dimensions: Page Events Source Location,Page Events Source City |
| 3 | Click on Explore Data from here option | Measures - Page Events #Events, Page Events #Users, Page Events #Applications |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events Source Location,Page Events Source City
- Measures - Page Events #Events, Page Events #Users, Page Events #Applications

## Notes

Migrated from TestRail C2462788. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
