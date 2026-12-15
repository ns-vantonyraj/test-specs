---
schema_version: 1
id: TC-2350
title: 'Validate Filters Data Discrepancy on the explorer of Top 5 Organization Units by # of Unsanctioned
  Risky Applications

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Cloud Risk Assessment-Dashboard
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
  - C2462775
  jira: []
---

## Objective

Validate Filters Data Discrepancy on the explorer of Top 5 Organization Units by # of Unsanctioned Risky Applications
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
| 2 | Update the values on the filter: | Dimensions: Page Events CCL,Page Events Organization Unit, Total |
| 3 | Page Events CCL | Measures - Page Events Sum - Total Bytes |
| 4 | Page Events Sanctioned (Yes / No) | — |
| 5 | Page Events Organization Unit | — |
| 6 | Page Events Event Date | — |

## Expected Results

- Widget data should show :
- Dimensions: Page Events CCL,Page Events Organization Unit, Total
- Measures - Page Events Sum - Total Bytes

## Notes

Migrated from TestRail C2462775. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Cloud Risk Assessment-Dashboard.
