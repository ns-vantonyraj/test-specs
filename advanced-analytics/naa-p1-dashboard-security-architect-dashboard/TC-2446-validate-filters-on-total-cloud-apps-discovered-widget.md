---
schema_version: 1
id: TC-2446
title: Validate Filters on Total Cloud Apps Discovered widget
product: Advanced Analytics
feature: NAA P1 Dashboard Security Architect Dashboard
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
  - C2462872
  jira: []
---

## Objective

Validate Filters on Total Cloud Apps Discovered widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Measures - Applications |
| 3 | Page Events Event Date | — |
| 4 | Page Events CCL | — |
| 5 | Page Events Access Method | — |

## Expected Results

- "Widget data should show :
- Measures - Applications

## Notes

Migrated from TestRail C2462872. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Security Architect Dashboard.
