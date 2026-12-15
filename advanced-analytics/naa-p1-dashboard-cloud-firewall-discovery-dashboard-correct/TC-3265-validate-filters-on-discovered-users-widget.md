---
schema_version: 1
id: TC-3265
title: Validate Filters on Discovered Users widget
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Firewall Discovery Dashboard - correct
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
  - C2464485
  jira: []
---

## Objective

Validate Filters on Discovered Users widget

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
| 2 | Update the values on the filter: | Measures - Cloud Firewall Events #Users |
| 3 | Cloud Firewall Events Event Date | — |
| 4 | Cloud Firewall Events Traffic Type | — |
| 5 | Cloud Firewall Events User Group | — |

## Expected Results

- Widget data should show :
- Measures - Cloud Firewall Events #Users

## Notes

Migrated from TestRail C2464485. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
