---
schema_version: 1
id: TC-3134
title: Validate Filters on  % of AI apps for which there is no security assessment of genAI by the vendor
  - Apps   widget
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
  - C2464184
  jira: []
---

## Objective

Validate Filters on  % of AI apps for which there is no security assessment of genAI by the vendor - Apps   widget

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
| 2 | Update the values on the filter: | Measures - Page Events #Applications" |
| 3 | Page Events Event Date | — |
| 4 | Page Events Category | — |
| 5 | Page Events Security assessment of GenAI vendor | — |
| 6 | Page Events Access Method | — |

## Expected Results

- "Widget data should show :
- Measures - Page Events #Applications"

## Notes

Migrated from TestRail C2464184. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Ai Risk Assessment dashboard.
