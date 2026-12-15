---
schema_version: 1
id: TC-1906
title: 'Validate Filters on Top 20 Applications by Total Bytes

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
  - C2462166
  jira: []
---

## Objective

Validate Filters on Top 20 Applications by Total Bytes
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
| 2 | Update the values on the filter: | Dimensions - Page Events Application, Page Events Category, Page Events CCL, Page Events Sanctioned (Yes/No) |
| 3 | Page Events Event Date | Measures -  Page Events #Users,  Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes |
| 4 | Page Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events Application, Page Events Category, Page Events CCL, Page Events Sanctioned (Yes/No)
- Measures -  Page Events #Users,  Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462166. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
