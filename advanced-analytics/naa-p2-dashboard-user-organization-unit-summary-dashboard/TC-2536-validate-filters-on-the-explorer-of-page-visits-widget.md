---
schema_version: 1
id: TC-2536
title: Validate Filters on the explorer of Page Visits widget
product: Advanced Analytics
feature: NAA P2 Dashboard User/Organization Unit Summary dashboard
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
  - C2463585
  jira: []
---

## Objective

Validate Filters on the explorer of Page Visits widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Event Timestamp, Page Events Site,  Page Events Category, Page Events URL |
| 3 | Page Events Event Date | — |
| 4 | Page Events User | — |
| 5 | Page Events User Group | — |
| 6 | Page Events Organization Unit | — |

## Expected Results

- Widget data should show :
- Dimensions - Application Events Event Timestamp, Page Events Site,  Page Events Category, Page Events URL

## Notes

Migrated from TestRail C2463585. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > User/Organization Unit Summary dashboard.
