---
schema_version: 1
id: TC-2744
title: Validate Filters on User Groups/OUs  widget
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
  - C2463793
  jira: []
---

## Objective

Validate Filters on User Groups/OUs  widget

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
| 2 | — | Measures - # of Groups |
| 3 | — | Dimensions - Alerts User Group |
| 4 | — | Calculations - Total Groups |

## Expected Results

- Widget data should show :
- Measures - # of Groups
- Dimensions - Alerts User Group
- Calculations - Total Groups

## Notes

Migrated from TestRail C2463793. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
