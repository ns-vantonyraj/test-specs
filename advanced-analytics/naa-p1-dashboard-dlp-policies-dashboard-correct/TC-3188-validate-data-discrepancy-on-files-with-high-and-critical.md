---
schema_version: 1
id: TC-3188
title: Validate Data Discrepancy on Files with High and Critical Severity widget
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
    name: TestDlpPoliciesDashboardWidgets::test_files_with_high_and_critical_severity_widget
traceability:
  covers:
  - C2464408
  jira: []
---

## Objective

Validate Data Discrepancy on Files with High and Critical Severity widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alert Object Name, Alerts Policy Name, Alerts DLP Rule, Alerts Applications, Alerts Destination Country, Alerts DLP Rule Count, Alerts Action |
| 3 | Click on Explore Data from here option | — |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alert Object Name, Alerts Policy Name, Alerts DLP Rule, Alerts Applications, Alerts Destination Country, Alerts DLP Rule Count, Alerts Action

## Notes

Migrated from TestRail C2464408. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
