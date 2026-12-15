---
schema_version: 1
id: TC-2360
title: 'Validate Filters Data Discrepancy on the explorer of Risky Applications with FileSharing over
  10GB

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
  - C2462785
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Risky Applications with FileSharing over 10GB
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
| 2 | Update the values on the filter: | Dimensions: Page Events Application |
| 3 | Page Events CCI | Measures - Page Events User, Page events Sum - Total Bytes |
| 4 | Page Events File Sharing | — |
| 5 | Page Events File Capacity | — |
| 6 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events Application
- Measures - Page Events User, Page events Sum - Total Bytes

## Notes

Migrated from TestRail C2462785. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
