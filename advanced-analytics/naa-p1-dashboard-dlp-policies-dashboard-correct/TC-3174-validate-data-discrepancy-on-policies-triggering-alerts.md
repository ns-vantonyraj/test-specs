---
schema_version: 1
id: TC-3174
title: 'Validate Data Discrepancy on Policies Triggering Alerts This Month

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard DLP Policies Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/dlp_policies_dashboard_test.py
    name: TestDlpPoliciesDashboardWidgets::test_policies_triggering_alerts_this_month
traceability:
  covers:
  - C2464394
  jira: []
---

## Objective

Validate Data Discrepancy on Policies Triggering Alerts This Month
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
| 1 | Verify the visual data on the widget | Widget data should show : |
| 2 | On the widget click the hamburger button | Dimensions - Period Over Period Name |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts , Alerts #Users, Policies, Reference Period, Difference, Previous Period |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Period Over Period Name
- Measures - Alerts #Alerts , Alerts #Users, Policies, Reference Period, Difference, Previous Period

## Notes

Migrated from TestRail C2464394. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
