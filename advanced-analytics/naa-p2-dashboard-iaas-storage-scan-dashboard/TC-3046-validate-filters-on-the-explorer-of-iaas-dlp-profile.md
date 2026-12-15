---
schema_version: 1
id: TC-3046
title: 'Validate Filters on the explorer of  IaaS DLP - Profile by # Objects widget'
product: Advanced Analytics
feature: NAA P2 Dashboard IaaS Storage Scan Dashboard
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
  - C2464096
  jira: []
---

## Objective

Validate Filters on the explorer of  IaaS DLP - Profile by # Objects widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts DLP Profile |
| 3 | Alerts Event Date | Measures - Alerts #Objects, #objects |
| 4 | Alerts Alert Type | Calculations- DLP Profile |
| 5 | Alerts Application | — |
| 6 | Alerts Access Method | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts DLP Profile
- Measures - Alerts #Objects, #objects
- Calculations- DLP Profile

## Notes

Migrated from TestRail C2464096. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > IaaS Storage Scan Dashboard.
