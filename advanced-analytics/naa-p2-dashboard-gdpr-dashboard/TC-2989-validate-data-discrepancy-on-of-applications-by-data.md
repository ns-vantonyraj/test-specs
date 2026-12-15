---
schema_version: 1
id: TC-2989
title: 'Validate Data Discrepancy on # of Applications by Data Deletion Terms widget'
product: Advanced Analytics
feature: NAA P2 Dashboard GDPR Dashboard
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
  - C2464038
  jira: []
---

## Objective

Validate Data Discrepancy on # of Applications by Data Deletion Terms widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Verify the visual data on the widget | "Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Page Events Erase Customer Data |
| 3 | Click on Explore Data from here option | Measures - Page Events #Applications" |
| 4 | Validate data | — |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Erase Customer Data
- Measures - Page Events #Applications"

## Notes

Migrated from TestRail C2464038. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > GDPR Dashboard.
