---
schema_version: 1
id: TC-2780
title: Validate Filters on Top Managed Apps with Downloads to Unmanaged Devices widget
product: Advanced Analytics
feature: 'NAA P2 Dashboard Risk Management: Cloud Services Dashboard'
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
  - C2463829
  jira: []
---

## Objective

Validate Filters on Top Managed Apps with Downloads to Unmanaged Devices widget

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
| 2 | — | Measures -  Application Events #Objects |
| 3 | — | 2.Dimensions - Application Events Application |

## Expected Results

- Widget data should show :
- Measures -  Application Events #Objects
- 2.Dimensions - Application Events Application

## Notes

Migrated from TestRail C2463829. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
