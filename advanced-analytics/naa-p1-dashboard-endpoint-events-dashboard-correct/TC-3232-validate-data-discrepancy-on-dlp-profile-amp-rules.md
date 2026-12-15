---
schema_version: 1
id: TC-3232
title: 'Validate Data Discrepancy on DLP Profile &amp; Rules Triggering Alerts

  widget'
product: Advanced Analytics
feature: NAA P1 Dashboard Endpoint Events Dashboard - correct
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/endpoint_events_dashboard_test.py
    name: TestEndpointEventsDashboardWidgets::test_dlp_profile_and_rules_triggering_alerts_widget
traceability:
  covers:
  - C2464452
  jira: []
---

## Objective

Validate Data Discrepancy on DLP Profile &amp; Rules Triggering Alerts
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
| 2 | On the widget click the hamburger button | Dimension - Endpoint Events DLP Profile, Endpoint Events DLP Rule, Endpoint Events DLP Incident ID |
| 3 | Click on Explore Data from here option | Measures - Endpoint Events # User, Endpoint Events # Alerts, Files |
| 4 | Validate data | — |

## Expected Results

- Widget data should show :
- Dimension - Endpoint Events DLP Profile, Endpoint Events DLP Rule, Endpoint Events DLP Incident ID
- Measures - Endpoint Events # User, Endpoint Events # Alerts, Files

## Notes

Migrated from TestRail C2464452. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Endpoint Events Dashboard - correct.
