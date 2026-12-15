---
schema_version: 1
id: TC-3285
title: Validate Filters on Top Users/Source IP by Blocked Events widget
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
  - C2464505
  jira: []
---

## Objective

Validate Filters on Top Users/Source IP by Blocked Events widget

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
| 2 | Update the values on the filter: | Dimensions - Cloud Firewall Events User, Cloud Firewall Events User Source IP |
| 3 | Cloud Firewall Events Event Date | Measures - Count Policy Name, Cloud Firewall Events #Events |
| 4 | Cloud Firewall Events Action | — |
| 5 | Cloud Firewall Events Traffic Type | — |
| 6 | Cloud Firewall Events User Group | — |

## Expected Results

- Widget data should show :
- Dimensions - Cloud Firewall Events User, Cloud Firewall Events User Source IP
- Measures - Count Policy Name, Cloud Firewall Events #Events

## Notes

Migrated from TestRail C2464505. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
