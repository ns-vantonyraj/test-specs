---
schema_version: 1
id: TC-3034
title: Validate Filters on the explorer of  DLP Profiles, Rules, Objects  Widget
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS DLP Scan Dashboard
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
  - C2464084
  jira: []
---

## Objective

Validate Filters on the explorer of  DLP Profiles, Rules, Objects  Widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts DLP Profile, Alerts DLP Rule |
| 3 | Alerts Event Date | Measures -  Alerts #objects |
| 4 | Alerts DLP Profile | — |
| 5 | Alerts Object Name | — |
| 6 | Alerts Application | — |
| 7 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Profile, Alerts DLP Rule
- Measures -  Alerts #objects

## Notes

Migrated from TestRail C2464084. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS DLP Scan Dashboard.
