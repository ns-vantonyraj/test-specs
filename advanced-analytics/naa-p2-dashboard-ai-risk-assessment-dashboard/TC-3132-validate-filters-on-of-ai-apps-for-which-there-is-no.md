---
schema_version: 1
id: TC-3132
title: Validate Filters on % of AI apps for which there is no security assessment of genAI by the vendor
  - Percentage  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Ai Risk Assessment dashboard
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
  - C2464182
  jira: []
---

## Objective

Validate Filters on % of AI apps for which there is no security assessment of genAI by the vendor - Percentage  widget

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
| 2 | Update the values on the filter: | Measures - Ai Application - risk Assessment, Ai Applications Total Count |
| 3 | Page Events Event Date | Calculations- Percentage of Ai Apps without vendor security assessment |
| 4 | Page Events Access Method | — |

## Expected Results

- Widget data should show :
- Measures - Ai Application - risk Assessment, Ai Applications Total Count
- Calculations- Percentage of Ai Apps without vendor security assessment

## Notes

Migrated from TestRail C2464182. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
