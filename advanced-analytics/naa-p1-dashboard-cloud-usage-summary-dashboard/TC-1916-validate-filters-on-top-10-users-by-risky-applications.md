---
schema_version: 1
id: TC-1916
title: 'Validate Filters on Top 10 Users by Risky Applications Usage

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Usage Summary-Dashboard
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
  - C2462176
  jira: []
---

## Objective

Validate Filters on Top 10 Users by Risky Applications Usage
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
| 2 | Update the values on the filter: | Dimensions - Page Events User, Page Events Organization Unit Level 1 |
| 3 | Page Events Event Date | Measures -  Page Events #Applications, Page Events #Sessions, Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes |
| 4 | Page Events CCL | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Organization Unit Level 1
- Measures -  Page Events #Applications, Page Events #Sessions, Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462176. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
