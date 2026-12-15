---
schema_version: 1
id: TC-3553
title: Threat Names returns the seeded alert_name values in relative order
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/threat_insights_map/test_threat_insights_map_dashboard_smoke.py
    name: TestThreatInsightsMapWidgetSmoke::test_scenario_names_ranking
traceability:
  covers:
  - C49313910
  jira: []
---

## Objective

Threat Names returns the seeded alert_name values in relative order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send ranking events with alert_type='Malware' (in the Names filter list) and distinct alert_name | Widget returns the seeded alert_name values in the expected relative order |
| 2 | Run the Threat Names widget query scoped to the scenario user_prefix | Exact count integers are not asserted (event-loss tolerant) |
| 3 | Assert exact alert_name value-string presence + relative order (exact counts dropped) | — |

## Expected Results

- Widget returns the seeded alert_name values in the expected relative order
- Exact count integers are not asserted (event-loss tolerant)

## Notes

Migrated from TestRail C49313910. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
