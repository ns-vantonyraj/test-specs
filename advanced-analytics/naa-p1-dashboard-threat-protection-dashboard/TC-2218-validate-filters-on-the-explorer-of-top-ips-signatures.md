---
schema_version: 1
id: TC-2218
title: 'Validate Filters on the explorer of Top IPS Signatures

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Protection -Dashboard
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
  - C2462634
  jira: []
---

## Objective

Validate Filters on the explorer of Top IPS Signatures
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
| 2 | Update the values on the filter: | Dimensions: Alerts Signature, Alerts Signature ID |
| 3 | Alerts Event Date | Measures : Alerts #Alerts , Alerts #Users |
| 4 | Alerts Alert Type | — |
| 5 | Alerts Signature ID | — |

## Expected Results

- Widget data should show :
- Dimensions: Alerts Signature, Alerts Signature ID
- Measures : Alerts #Alerts , Alerts #Users

## Notes

Migrated from TestRail C2462634. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Protection -Dashboard.
