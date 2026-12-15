---
schema_version: 1
id: TC-2738
title: Validate Filters on Applications widget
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
  - C2463787
  jira: []
---

## Objective

Validate Filters on Applications widget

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
| 2 | Update the values on the filter: | Measures - Application Events #Applications |
| 3 | Application Events Event Date | — |

## Expected Results

- Widget data should show :
- Measures - Application Events #Applications

## Notes

Migrated from TestRail C2463787. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
