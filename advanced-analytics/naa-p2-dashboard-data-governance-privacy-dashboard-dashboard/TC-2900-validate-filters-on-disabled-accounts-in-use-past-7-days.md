---
schema_version: 1
id: TC-2900
title: Validate Filters on Disabled Accounts in Use (Past 7 days)  widget
product: Advanced Analytics
feature: NAA P2 Dashboard Data Governance & Privacy Dashboard Dashboard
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
  - C2463949
  jira: []
---

## Objective

Validate Filters on Disabled Accounts in Use (Past 7 days)  widget

## Preconditions

- Data should be populated in the widgets

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Widget data should show : |
| 2 | — | Measures - Application Events #Applications |
| 3 | — | Dimensions - Appliction Events User, Appliction Events  Device Type, Appliction Events  Device Classification |

## Expected Results

- Widget data should show :
- Measures - Application Events #Applications
- Dimensions - Appliction Events User, Appliction Events  Device Type, Appliction Events  Device Classification

## Notes

Migrated from TestRail C2463949. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Data Governance & Privacy Dashboard Dashboard.
