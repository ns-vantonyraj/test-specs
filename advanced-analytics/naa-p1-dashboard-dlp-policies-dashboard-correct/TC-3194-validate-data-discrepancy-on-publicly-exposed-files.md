---
schema_version: 1
id: TC-3194
title: 'Validate Data Discrepancy on Publicly Exposed Files with DLP Violations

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
    name: TestDlpPoliciesDashboardWidgets::test_publicly_exposed_files_with_dlp_violations_widget
traceability:
  covers:
  - C2464414
  jira: []
---

## Objective

Validate Data Discrepancy on Publicly Exposed Files with DLP Violations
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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Object Name, Alerts Exposure, Alerts Policy Name, Alerts Application, Alerts DLP Rule, Alerts DLP Rule Severity, Alerts Action, Alerts Access Method |
| 3 | Click on Explore Data from here option | Measures - Alerts # Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Object Name, Alerts Exposure, Alerts Policy Name, Alerts Application, Alerts DLP Rule, Alerts DLP Rule Severity, Alerts Action, Alerts Access Method
- Measures - Alerts # Alerts

## Notes

Migrated from TestRail C2464414. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
