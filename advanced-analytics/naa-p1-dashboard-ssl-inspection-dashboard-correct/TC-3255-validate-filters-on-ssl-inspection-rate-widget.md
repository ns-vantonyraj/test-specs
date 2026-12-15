---
schema_version: 1
id: TC-3255
title: Validate Filters on SSL Inspection Rate widget
product: Advanced Analytics
feature: NAA P1 Dashboard SSL Inspection Dashboard - correct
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
  - C2464475
  jira: []
---

## Objective

Validate Filters on SSL Inspection Rate widget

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
| 2 | Update the values on the filter: | Measures - Sum - Bypassed Traffic - Total Bytes(GB), Sum - Inspected Traffic - Total Bytes(GB) |
| 3 | Transaction Events Event Date | Calculations- SSL Inspection - Total Bytes |
| 4 | Transaction Events Request Hostname | — |

## Expected Results

- Widget data should show :
- Measures - Sum - Bypassed Traffic - Total Bytes(GB), Sum - Inspected Traffic - Total Bytes(GB)
- Calculations- SSL Inspection - Total Bytes

## Notes

Migrated from TestRail C2464475. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > SSL Inspection Dashboard - correct.
