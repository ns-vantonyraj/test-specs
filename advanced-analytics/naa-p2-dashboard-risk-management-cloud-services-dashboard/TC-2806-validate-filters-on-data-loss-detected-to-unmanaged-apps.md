---
schema_version: 1
id: TC-2806
title: Validate Filters on  Data Loss Detected to Unmanaged Apps  widget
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
  - C2463855
  jira: []
---

## Objective

Validate Filters on  Data Loss Detected to Unmanaged Apps  widget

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
| 2 | — | Measures - Alerts Sum- DLP Rule Count |
| 3 | — | 2.Dimensions - Alerts DLP Rule Severity ,Alerts Action |

## Expected Results

- Widget data should show :
- Measures - Alerts Sum- DLP Rule Count
- 2.Dimensions - Alerts DLP Rule Severity ,Alerts Action

## Notes

Migrated from TestRail C2463855. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
