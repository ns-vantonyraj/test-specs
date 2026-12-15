---
schema_version: 1
id: TC-1826
title: 'Validate Filters on the explorer of AI Websites (Page Events data)

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard AI Usage dashboard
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
  - C2462008
  jira: []
---

## Objective

Validate Filters on the explorer of AI Websites (Page Events data)
widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events Site, Page Event category, Page Events URL |
| 3 | Page Events Event Date | Measures - Page Users, Page Events, Page Blocked Events |
| 4 | Page Events Application | — |
| 5 | Page Events Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Site, Page Event category, Page Events URL
- Measures - Page Users, Page Events, Page Blocked Events

## Notes

Migrated from TestRail C2462008. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > AI Usage dashboard.
