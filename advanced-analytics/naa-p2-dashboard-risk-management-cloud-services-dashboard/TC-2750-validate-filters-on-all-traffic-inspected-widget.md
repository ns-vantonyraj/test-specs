---
schema_version: 1
id: TC-2750
title: Validate Filters on All Traffic Inspected   widget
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
  - C2463799
  jira: []
---

## Objective

Validate Filters on All Traffic Inspected   widget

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
| 2 | Update the values on the filter: | Measures -Page Events Sum - Total Bytes  (GB) |
| 3 | Page Events Event Date | — |
| 4 | Page Events SSL Decrypt Policy (Yes / No) | — |
| 5 | Page Events Bypass Traffic (Yes / No) | — |

## Expected Results

- Widget data should show :
- Measures -Page Events Sum - Total Bytes  (GB)

## Notes

Migrated from TestRail C2463799. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Risk Management: Cloud Services Dashboard.
