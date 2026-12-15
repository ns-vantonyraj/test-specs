---
schema_version: 1
id: TC-2730
title: Validate Filters on % of Traffic that is steered and NOT bypassed widget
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
  - C2463779
  jira: []
---

## Objective

Validate Filters on % of Traffic that is steered and NOT bypassed widget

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
| 2 | Update the values on the filter: | Measures - Page Events #Events, Bypassed Total Events |
| 3 | Page Events Event Date | Calculations - Letter Grade , Percentage not Inspected |

## Expected Results

- Widget data should show :
- Measures - Page Events #Events, Bypassed Total Events
- Calculations - Letter Grade , Percentage not Inspected

## Notes

Migrated from TestRail C2463779. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
