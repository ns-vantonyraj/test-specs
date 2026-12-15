---
schema_version: 1
id: TC-1915
title: 'Validate Data Discrepancy on Top 10 Users by Risky Applications Usage

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Usage Summary-Dashboard
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: manual-backlog
automation:
  test_refs: []
traceability:
  covers:
  - C2462175
  jira: []
---

## Objective

Validate Data Discrepancy on Top 10 Users by Risky Applications Usage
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Page Events User, Page Events Organization Unit Level 1 |
| 3 | Click on Explore Data from here option | Measures -  Page Events #Applications, Page Events #Sessions, Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Organization Unit Level 1
- Measures -  Page Events #Applications, Page Events #Sessions, Page Events Sum - Bytes Uploaded , Page Events Sum - Bytes Downloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462175. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Usage Summary-Dashboard.
