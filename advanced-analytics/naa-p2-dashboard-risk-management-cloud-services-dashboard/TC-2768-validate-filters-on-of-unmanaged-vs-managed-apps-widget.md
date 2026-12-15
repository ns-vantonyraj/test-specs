---
schema_version: 1
id: TC-2768
title: Validate Filters on % of Unmanaged vs. Managed Apps  widget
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
  - C2463817
  jira: []
---

## Objective

Validate Filters on % of Unmanaged vs. Managed Apps  widget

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
| 2 | — | Measures -  Possible Corporate Instances,Application Events #Instances ,Tagged Corporate Instances |
| 3 | — | Calculations -   Letter Grade ,% of Completed Tagging |

## Expected Results

- Widget data should show :
- Measures -  Possible Corporate Instances,Application Events #Instances ,Tagged Corporate Instances
- Calculations -   Letter Grade ,% of Completed Tagging

## Notes

Migrated from TestRail C2463817. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
