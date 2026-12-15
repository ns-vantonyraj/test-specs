---
schema_version: 1
id: TC-3549
title: Map widget returns paired-endpoint rows for every alert_type in the Map filter list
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
    name: TestThreatInsightsMapWidgetSmoke::test_scenario_paired_endpoints_map
traceability:
  covers:
  - C49313906
  jira: []
---

## Objective

Map widget returns paired-endpoint rows for every alert_type in the Map filter list

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send one paired (src+dst geo populated) alert per alert_type in MAP_ALERT_TYPES ('Malware','c2','ips','malsite','threat hunting') | Map widget returns data for the paired_endpoints scenario with both src and dst geo present |
| 2 | After the bounded ingestion wait, run the Map widget query scoped to the scenario user_prefix | — |
| 3 | Assert Map data is returned with both endpoints present (laser-line case) | — |

## Expected Results

- Map widget returns data for the paired_endpoints scenario with both src and dst geo present

## Notes

Migrated from TestRail C49313906. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
