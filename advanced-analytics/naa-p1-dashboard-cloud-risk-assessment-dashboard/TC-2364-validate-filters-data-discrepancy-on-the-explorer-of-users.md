---
schema_version: 1
id: TC-2364
title: 'Validate Filters Data Discrepancy on the explorer of Users by Location

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462789
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Users by Location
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
| 2 | Update the values on the filter: | Dimensions: Page Events Source Location,Page Events Source City |
| 3 | Page Events Source City | Measures - Page Events #Events, Page Events #Users, Page Events #Applications |
| 4 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events Source Location,Page Events Source City
- Measures - Page Events #Events, Page Events #Users, Page Events #Applications

## Notes

Migrated from TestRail C2462789. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
