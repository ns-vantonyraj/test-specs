---
schema_version: 1
id: TC-2732
title: Validate Filters on Categories &amp; Activity Risk Level Currently Allowed widget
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
  - C2463781
  jira: []
---

## Objective

Validate Filters on Categories &amp; Activity Risk Level Currently Allowed widget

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
| 2 | — | Measures - Application  Events #Events |
| 3 | — | Dimensions - Application Events Category ,Default Allow ,Activity Risk |

## Expected Results

- Widget data should show :
- Measures - Application  Events #Events
- Dimensions - Application Events Category ,Default Allow ,Activity Risk

## Notes

Migrated from TestRail C2463781. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
