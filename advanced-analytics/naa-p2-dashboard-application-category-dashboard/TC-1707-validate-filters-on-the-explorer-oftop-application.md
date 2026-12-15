---
schema_version: 1
id: TC-1707
title: "Validate Filters on the explorer ofTop Application by # Events\r\ns widget"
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
  - C2457900
  jira: []
---

## Objective

Validate Filters on the explorer ofTop Application by # Events
s widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Applications |
| 3 | Event Date: Last 90 Days | Measures - Application Events Events |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Applications
- Measures - Application Events Events

## Notes

Migrated from TestRail C2457900. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
