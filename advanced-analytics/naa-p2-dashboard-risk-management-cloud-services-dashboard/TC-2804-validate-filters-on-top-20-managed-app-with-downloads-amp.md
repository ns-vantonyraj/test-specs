---
schema_version: 1
id: TC-2804
title: Validate Filters on  Top 20 Managed App with Downloads &amp; Data Loss  widget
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
  - C2463853
  jira: []
---

## Objective

Validate Filters on  Top 20 Managed App with Downloads &amp; Data Loss  widget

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
| 2 | — | Measures - Application Events  Sum- DLP Rule Count |
| 3 | — | 2.Dimensions - Application Events DLP Rule Severity ,Application Events Application |

## Expected Results

- Widget data should show :
- Measures - Application Events  Sum- DLP Rule Count
- 2.Dimensions - Application Events DLP Rule Severity ,Application Events Application

## Notes

Migrated from TestRail C2463853. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
