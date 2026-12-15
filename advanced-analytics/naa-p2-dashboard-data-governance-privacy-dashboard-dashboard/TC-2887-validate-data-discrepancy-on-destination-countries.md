---
schema_version: 1
id: TC-2887
title: 'Validate Data Discrepancy on Destination Countries / Applications by # Files (Top 10)  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463936
  jira: []
---

## Objective

Validate Data Discrepancy on Destination Countries / Applications by # Files (Top 10)  widget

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
| 2 | On the widget click the hamburger button | Measures - Application Events #Objects |
| 3 | Click on Explore Data from here option | Dimensions - Application Events Destination Country,Application Events Application ,Application Events CCL |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Objects
- Dimensions - Application Events Destination Country,Application Events Application ,Application Events CCL

## Notes

Migrated from TestRail C2463936. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
