---
schema_version: 1
id: TC-3269
title: Validate Filters on Policies Accessed widget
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
  - C2464489
  jira: []
---

## Objective

Validate Filters on Policies Accessed widget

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
| 2 | Update the values on the filter: | Measures - Count Of Policy Name |
| 3 | Cloud Firewall Events Event Date | — |
| 4 | Cloud Firewall Events Traffic Type | — |
| 5 | Cloud Firewall Events User Group | — |

## Expected Results

- Widget data should show :
- Measures - Count Of Policy Name

## Notes

Migrated from TestRail C2464489. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
