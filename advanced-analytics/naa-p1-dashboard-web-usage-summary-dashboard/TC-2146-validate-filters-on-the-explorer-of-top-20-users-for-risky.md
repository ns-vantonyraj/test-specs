---
schema_version: 1
id: TC-2146
title: 'Validate Filters on the explorer of Top 20 Users for Risky Categories

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Web Usage Summary-Dashboard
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
  - C2462562
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 Users for Risky Categories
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
| 2 | Update the values on the filter: | Dimensions - Page Events User, Page Events Category, Page Events Site, Page Events Bytes Uploaded, Page Events Bytes Downloaded, Page Events Total Bytes |
| 3 | Page Events Category | — |
| 4 | Page Events Event Date | — |
| 5 | Page Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Category, Page Events Site, Page Events Bytes Uploaded, Page Events Bytes Downloaded, Page Events Total Bytes

## Notes

Migrated from TestRail C2462562. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Usage Summary-Dashboard.
