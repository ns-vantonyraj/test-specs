---
schema_version: 1
id: TC-3550
title: Map widget returns a point-only row for the single-endpoint IPS case (src geo absent)
product: Advanced Analytics
feature: NAA P1 Dashboard Threat Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/threat_insights_map/test_threat_insights_map_dashboard_smoke.py
    name: TestThreatInsightsMapWidgetSmoke::test_scenario_single_endpoint_ips_map
traceability:
  covers:
  - C49313907
  jira: []
---

## Objective

Map widget returns a point-only row for the single-endpoint IPS case (src geo absent)

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send one IPS-type alert with only destination geo populated and source geo null/absent (ENG-1047034 point-only IPS case) | Map widget returns a row with dst geo present and src geo absent |
| 2 | Run the Map widget query scoped to the scenario user_prefix | Covers ENG-1047034's "some IPS signatures have only one endpoint and are still mapped as a point" |
| 3 | Assert dst geo present and src geo absent (point-only, no laser line) | — |

## Expected Results

- Map widget returns a row with dst geo present and src geo absent
- Covers ENG-1047034's "some IPS signatures have only one endpoint and are still mapped as a point"

## Notes

Migrated from TestRail C49313907. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
