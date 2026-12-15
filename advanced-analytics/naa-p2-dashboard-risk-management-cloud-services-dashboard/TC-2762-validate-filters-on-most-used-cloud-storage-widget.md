---
schema_version: 1
id: TC-2762
title: Validate Filters on Most Used Cloud Storage  widget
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
  - C2463811
  jira: []
---

## Objective

Validate Filters on Most Used Cloud Storage  widget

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
| 2 | — | Measures -  Application Events #Events |
| 3 | — | Dimensions - Shortened App |

## Expected Results

- Widget data should show :
- Measures -  Application Events #Events
- Dimensions - Shortened App

## Notes

Migrated from TestRail C2463811. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
