---
schema_version: 1
id: TC-2888
title: 'Validate Filters on Destination Countries / Applications by # Files (Top 10)  widget'
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463937
  jira: []
---

## Objective

Validate Filters on Destination Countries / Applications by # Files (Top 10)  widget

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
| 2 | — | Measures - Application Events #Objects |
| 3 | — | Dimensions - Application Events Destination Country,Application Events Application ,Application Events CCL |

## Expected Results

- Widget data should show :
- Measures - Application Events #Objects
- Dimensions - Application Events Destination Country,Application Events Application ,Application Events CCL

## Notes

Migrated from TestRail C2463937. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
