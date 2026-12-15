---
schema_version: 1
id: TC-3339
title: Validate Filters on theFiles with PII/PHI/PCI Data this period widget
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
  - C2464704
  jira: []
---

## Objective

Validate Filters on theFiles with PII/PHI/PCI Data this period widget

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
| 2 | Update the values on the filter: | Dimensions - Period Over Period Period Name |
| 3 | Alerts Alert Type | Measures - Alerts #Objects, Reference Period, Difference, Previous Period |
| 4 | Alerts DLP Profile | — |
| 5 | Alerts Event Date | — |
| 6 | Period Over Period Reference Date | — |
| 7 | Period Over Period Timeframe | — |
| 8 | Alerts Sanctioned (Yes / No) | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Period Name
- Measures - Alerts #Objects, Reference Period, Difference, Previous Period

## Notes

Migrated from TestRail C2464704. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Protection Dashboard.
