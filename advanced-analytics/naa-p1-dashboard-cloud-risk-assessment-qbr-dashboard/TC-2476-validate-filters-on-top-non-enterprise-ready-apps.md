---
schema_version: 1
id: TC-2476
title: Validate Filters on Top Non Enterprise-Ready Apps by Uploads Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462902
  jira: []
---

## Objective

Validate Filters on Top Non Enterprise-Ready Apps by Uploads Widget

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
| 2 | Update the values on the filter: | Dimensions - Application, Category, CCL, Sanctioned (Yes / No) |
| 3 | Page Events Event Date Required | Measures - Users, Sum - Bytes Uploaded (MB) |
| 4 | Page Events CCL | — |
| 5 | Page Events Access Method | — |
| 6 | Page Events Sanctioned (Yes / No) | — |
| 7 | Page Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Application, Category, CCL, Sanctioned (Yes / No)
- Measures - Users, Sum - Bytes Uploaded (MB)

## Notes

Migrated from TestRail C2462902. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
