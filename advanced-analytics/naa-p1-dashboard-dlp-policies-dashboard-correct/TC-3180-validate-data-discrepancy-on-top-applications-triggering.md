---
schema_version: 1
id: TC-3180
title: Validate Data Discrepancy on Top Applications Triggering DLP Alerts widget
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
    name: TestDlpPoliciesDashboardWidgets::test_top_applications_triggering_dlp_alerts_widget
traceability:
  covers:
  - C2464400
  jira: []
---

## Objective

Validate Data Discrepancy on Top Applications Triggering DLP Alerts widget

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
| 2 | On the widget click the hamburger button | Dimensions- Alerts DLP rule severity,  Alerts Application, Pivot Ranks pivot Rank |
| 3 | Click on Explore Data from here option | Measures - Alerts # Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions- Alerts DLP rule severity,  Alerts Application, Pivot Ranks pivot Rank
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464400. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
