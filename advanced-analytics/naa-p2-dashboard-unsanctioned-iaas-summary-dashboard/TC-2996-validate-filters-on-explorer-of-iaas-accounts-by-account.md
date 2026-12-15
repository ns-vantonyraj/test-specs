---
schema_version: 1
id: TC-2996
title: Validate Filters on explorer of IaaS Accounts by Account IDs, and Users widget
product: Advanced Analytics
feature: NAA P2 Dashboard Unsanctioned IaaS Summary dashboard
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
  - C2464045
  jira: []
---

## Objective

Validate Filters on explorer of IaaS Accounts by Account IDs, and Users widget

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
| 2 | Update the values on the filter: | Dimensions - Application Events Applications Instance ID, Formatted Instance ID, Application Events User |
| 3 | Application Events Event Date | Measures - Application Events #Users |
| 4 | Application Events Application | — |
| 5 | Application Events Application Instance ID | — |
| 6 | Application Events Access Method | — |

## Expected Results

- "Widget data should show :
- Dimensions - Application Events Applications Instance ID, Formatted Instance ID, Application Events User
- Measures - Application Events #Users

## Notes

Migrated from TestRail C2464045. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Unsanctioned IaaS Summary dashboard.
