---
schema_version: 1
id: TC-3361
title: 'Validate Filters on Convertor Applications with Data Owned by Vendor

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464726
  jira: []
---

## Objective

Validate Filters on Convertor Applications with Data Owned by Vendor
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
| 1 | Go to Explorer | "Widget data should show : |
| 2 | Update the values on the filter: | Dimensions - Page Events Applications |
| 3 | Page Events Application | Measures - Page Events #Users,  Page Events #Sessions, page Events Sum - Bytes Downloaded, page Events Sum - Bytes Uploaded, page Events Sum - Total Bytes |

## Expected Results

- "Widget data should show :
- Dimensions - Page Events Applications
- Measures - Page Events #Users,  Page Events #Sessions, page Events Sum - Bytes Downloaded, page Events Sum - Bytes Uploaded, page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2464726. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
