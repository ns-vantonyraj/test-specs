---
schema_version: 1
id: TC-2042
title: 'Validate Filters on explorer of Top 15 Categories by # of DLP Alerts widget'
product: Advanced Analytics
feature: NAA P1 Dashboard CISO Dashboard_Dashboard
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
  - C2462349
  jira: []
---

## Objective

Validate Filters on explorer of Top 15 Categories by # of DLP Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts DLP Rule Severity |
| 3 | Application Events Event Date | Measures - Alerts |
| 4 | Application Events Application | — |
| 5 | Application Events Other Category | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Rule Severity
- Measures - Alerts

## Notes

Migrated from TestRail C2462349. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > CISO Dashboard_Dashboard.
