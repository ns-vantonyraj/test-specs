---
schema_version: 1
id: TC-1739
title: 'Validate Filters on the explorer ofTop 10 Applications by # Alerts widget'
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
  - C2457932
  jira: []
---

## Objective

Validate Filters on the explorer ofTop 10 Applications by # Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Application |
| 3 | Event Date: Last 90 Days | Measures - Application Alerts |
| 4 | Category : Cloud Storage | — |
| 5 | Managed Apps (Yes / No) : Yes | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Application
- Measures - Application Alerts

## Notes

Migrated from TestRail C2457932. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
