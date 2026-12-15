---
schema_version: 1
id: TC-3198
title: Validate Data Discrepancy on Detail for a Given Policy widget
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
    name: TestDlpPoliciesDashboardWidgets::test_detail_for_a_given_policy_widget
traceability:
  covers:
  - C2464418
  jira: []
---

## Objective

Validate Data Discrepancy on Detail for a Given Policy widget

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
| 2 | On the widget click the hamburger button | Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Application, Alerts Application Instance Id,  Alerts DLP Rule Severity, Alerts Activity , Alerts Action |
| 3 | Click on Explore Data from here option | Measures - Alerts #Alerts |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimensions - Alerts Policy Name, Alerts DLP Rule, Alerts Application, Alerts Application Instance Id,  Alerts DLP Rule Severity, Alerts Activity , Alerts Action
- Measures - Alerts #Alerts

## Notes

Migrated from TestRail C2464418. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > DLP Policies Dashboard - correct.
