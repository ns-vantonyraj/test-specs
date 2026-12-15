---
schema_version: 1
id: TC-2832
title: Validate Filters on the explorer of Top 10 Actions with DLP Policies widget
product: Advanced Analytics
feature: NAA P2 Dashboard Security Operations Dashboard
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
  - C2463881
  jira: []
---

## Objective

Validate Filters on the explorer of Top 10 Actions with DLP Policies widget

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
| 2 | Update the values on the filter: | Dimensions - Alert Action |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Alert Type | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Action
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2463881. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Security Operations Dashboard.
