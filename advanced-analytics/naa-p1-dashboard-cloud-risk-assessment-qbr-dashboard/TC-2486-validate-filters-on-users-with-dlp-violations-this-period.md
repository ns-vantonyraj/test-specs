---
schema_version: 1
id: TC-2486
title: Validate Filters on Users With DLP Violations this period Widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment QBR-dashboard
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
  - C2462912
  jira: []
---

## Objective

Validate Filters on Users With DLP Violations this period Widget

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
| 3 | Álerts Alert Type | — |
| 4 | Álerts Event Date Required | — |
| 5 | Álerts Sanctioned (Yes / No) | — |
| 6 | Álerts Access Method | — |
| 7 | Álerts User | — |

## Expected Results

- Widget data should show :
- Measures - Users

## Notes

Migrated from TestRail C2462912. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment QBR-dashboard.
