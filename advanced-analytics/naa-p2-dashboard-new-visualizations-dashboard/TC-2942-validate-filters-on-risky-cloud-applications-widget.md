---
schema_version: 1
id: TC-2942
title: Validate Filters on Risky Cloud Applications widget
product: Advanced Analytics
feature: NAA P2 Dashboard New Visualizations Dashboard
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
  - C2463991
  jira: []
---

## Objective

Validate Filters on Risky Cloud Applications widget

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
| 2 | Update the values on the filter: | Dimensions - Page Events #Applications,#ofRiskyApps |
| 3 | Page Events Event Date | Measures - Page Events Sum - Total Bytes |

## Expected Results

- Widget data should show :
- Dimensions - Page Events #Applications,#ofRiskyApps
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2463991. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > New Visualizations Dashboard.
