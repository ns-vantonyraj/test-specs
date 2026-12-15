---
schema_version: 1
id: TC-2932
title: "Validate Filters on the explorer ofRBI Templates Applied\r\n widget"
product: Advanced Analytics
feature: NAA P2 Dashboard Remote Browser Isolation (RBI) Web Traffic Dashboard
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
  - C2463981
  jira: []
---

## Objective

Validate Filters on the explorer ofRBI Templates Applied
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
| 2 | Update the values on the filter: | Dimensions - Page Events RBI Template Name, Page Events Category |
| 3 | Page Events Event Date | — |
| 4 | Page Events Action | — |

## Expected Results

- Widget data should show :
- Dimensions - Page Events RBI Template Name, Page Events Category

## Notes

Migrated from TestRail C2463981. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Remote Browser Isolation (RBI) Web Traffic Dashboard.
