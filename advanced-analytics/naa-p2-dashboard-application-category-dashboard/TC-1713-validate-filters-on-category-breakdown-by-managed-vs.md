---
schema_version: 1
id: TC-1713
title: Validate Filters on Category Breakdown by Managed vs. Unmanage widget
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
  - C2457906
  jira: []
---

## Objective

Validate Filters on Category Breakdown by Managed vs. Unmanage widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events category |
| 3 | Event Date: Last 90 Days | Measures - Managed Apps, Unmanaged Apps, Application Events Applications |
| 4 | Category : Cloud Storage | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events category
- Measures - Managed Apps, Unmanaged Apps, Application Events Applications

## Notes

Migrated from TestRail C2457906. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Application Category Dashboard.
