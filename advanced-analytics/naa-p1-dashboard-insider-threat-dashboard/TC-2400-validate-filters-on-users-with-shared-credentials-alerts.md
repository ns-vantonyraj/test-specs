---
schema_version: 1
id: TC-2400
title: 'Validate Filters on # Users with Shared Credentials Alerts Widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Insider Threat Dashboard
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
  - C2462826
  jira: []
---

## Objective

Validate Filters on # Users with Shared Credentials Alerts Widget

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
| 2 | Update the values on the filter: | Measures - Users |
| 3 | Álerts Event Date Required | — |
| 4 | Álerts Alert Name | — |
| 5 | Álerts User Group | — |
| 6 | Álerts User | — |

## Expected Results

- Widget data should show :
- Measures - Users

## Notes

Migrated from TestRail C2462826. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Insider Threat Dashboard.
