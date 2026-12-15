---
schema_version: 1
id: TC-3000
title: 'Validate Filters on explorer of IaaS Inline Alerts by Users, Applications, Alert Names and # Alerts
  widget'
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
  - C2464049
  jira: []
---

## Objective

Validate Filters on explorer of IaaS Inline Alerts by Users, Applications, Alert Names and # Alerts widget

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
| 2 | Update the values on the filter: | Dimensions - Alerts Events Date, Alerts User, Alerts Applications, Alerts Alert Type, Alerts Alert Name, Alerts Object Name, Alerts Access Method |
| 3 | Alerts Event Date | Measures - Alerts #Alerts |
| 4 | Alerts Application | — |
| 5 | Alerts Access Method | — |
| 6 | Alerts User | — |
| 7 | Alerts Application Instance ID | — |

## Expected Results

- "Widget data should show :
- Dimensions - Alerts Events Date, Alerts User, Alerts Applications, Alerts Alert Type, Alerts Alert Name, Alerts Object Name, Alerts Access Method
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464049. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P2 Dashboard > Unsanctioned IaaS Summary dashboard.
