---
schema_version: 1
id: TC-3559
title: Map widget includes an action='allow' DLP alert (no derived_action exclusion)
product: Advanced Analytics
feature: NAA P1 Dashboard Data Security Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/data_security_insights_map/test_data_security_insights_map_dashboard_smoke.py
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_map_includes_allow_action_alert
traceability:
  covers:
  - C49313917
  jira: []
---

## Objective

Map widget includes an action='allow' DLP alert (no derived_action exclusion)

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send one DLP alert with action='allow' (allow_action_excluded scenario) | The allow-action alert IS present in the Map widget (NOT excluded) |
| 2 | Run the Map widget query scoped to the scenario user_prefix | The Map widget has no derived_action self-join and no derived_action<>'allow' filter (only alert_type='DLP') |
| 3 | Assert the allow-action alert is present in Map results | — |

## Expected Results

- The allow-action alert IS present in the Map widget (NOT excluded)
- The Map widget has no derived_action self-join and no derived_action<>'allow' filter (only alert_type='DLP')

## Notes

Migrated from TestRail C49313917. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
