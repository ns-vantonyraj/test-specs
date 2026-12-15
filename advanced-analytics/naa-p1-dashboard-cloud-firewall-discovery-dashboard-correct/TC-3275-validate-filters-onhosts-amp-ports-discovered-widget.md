---
schema_version: 1
id: TC-3275
title: Validate Filters onHosts &amp; Ports Discovered widget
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
  - C2464495
  jira: []
---

## Objective

Validate Filters onHosts &amp; Ports Discovered widget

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
| 2 | Update the values on the filter: | Dimensions - Cloud Firewall Events Policy Name, IP Protocol/ Destination Port |
| 3 | Cloud Firewall Events Event Date | Measures - Cloud Firewall Events #Users, Cloud Firewall Events Sum - Total Bytes(GB),Cloud Firewall Events #Events |
| 4 | Cloud Firewall Events Traffic Type | — |
| 5 | Cloud Firewall Events Action | — |
| 6 | Cloud Firewall Events User Group | — |

## Expected Results

- Widget data should show :
- Dimensions - Cloud Firewall Events Policy Name, IP Protocol/ Destination Port
- Measures - Cloud Firewall Events #Users, Cloud Firewall Events Sum - Total Bytes(GB),Cloud Firewall Events #Events

## Notes

Migrated from TestRail C2464495. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Firewall Discovery Dashboard - correct.
