---
schema_version: 1
id: TC-3227
title: 'Validate Filters on the Top 10 Active Users by #Events

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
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
  - C2464447
  jira: []
---

## Objective

Validate Filters on the Top 10 Active Users by #Events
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
| 2 | Update the values on the filter: | 1.Dimension - EndPoints Event Username |
| 3 | Page Events Event Date | Measures - Endpoint Events #Events" |

## Expected Results

- "Widget data should show :
- 1.Dimension - EndPoints Event Username
- Measures - Endpoint Events #Events"

## Notes

Migrated from TestRail C2464447. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
