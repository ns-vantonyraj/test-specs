---
schema_version: 1
id: TC-2368
title: 'Validate Filters Data Discrepancy on the explorer of User Activity by Sessions, Applications and
  Total Bytes

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462793
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of User Activity by Sessions, Applications and Total Bytes
widget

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
| 2 | Update the values on the filter: | Dimensions: Page Events User |
| 3 | Applications Event Date | Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes |
| 4 | Applications Event Activity | Calculations - App Count 99th Percentile, Session Count 99th Percentile |
| 5 | Applications Events File Size | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events User
- Measures - Page Events #Applications,Page Events #Sessions, Page Events Sum - Total Bytes
- Calculations - App Count 99th Percentile, Session Count 99th Percentile

## Notes

Migrated from TestRail C2462793. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
