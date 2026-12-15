---
schema_version: 1
id: TC-3341
title: 'Validate Filters on the DLP Policy/Profile Hits

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Data Protection Dashboard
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
  - C2464706
  jira: []
---

## Objective

Validate Filters on the DLP Policy/Profile Hits
widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Source Country, Formatted Source Country, Alerts Policy Name, Alerts DLP Name, Alerts Applications, Alerts Destination Country, Formatted Destination Country |
| 3 | Alerts Alert Type | Measures - Alerts #Alerts |
| 4 | Alerts DLP Profile | — |
| 5 | Alerts Application | — |
| 6 | Alerts Event Date | — |
| 7 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Source Country, Formatted Source Country, Alerts Policy Name, Alerts DLP Name, Alerts Applications, Alerts Destination Country, Formatted Destination Country
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464706. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
