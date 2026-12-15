---
schema_version: 1
id: TC-1902
title: 'Validate Filters on Top 10 Categories by Bytes Uploaded/Downloaded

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
  - C2462162
  jira: []
---

## Objective

Validate Filters on Top 10 Categories by Bytes Uploaded/Downloaded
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
| 2 | Update the values on the filter: | Dimensions - Page Events Category |
| 3 | Page Events Traffic Type | Measures - Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes |
| 4 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Category
- Measures - Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462162. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
