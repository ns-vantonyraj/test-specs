---
schema_version: 1
id: TC-2140
title: 'Validate Filters on the explorer of Top 20 Users by Total Bytes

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
  - C2462556
  jira: []
---

## Objective

Validate Filters on the explorer of Top 20 Users by Total Bytes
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
| 3 | Page Events Event Date | Measures - Page Events #Sessions, Page Events Sum - Bytes Uploaded, Page Events Sum - Bytes Dwonloaded, Page Events Sum - Total Bytes |
| 4 | Page Events Traffic Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events User, Page Events Organization Unit Level 1
- Measures - Page Events #Sessions, Page Events Sum - Bytes Uploaded, Page Events Sum - Bytes Dwonloaded, Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462556. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Web Usage Summary-Dashboard.
