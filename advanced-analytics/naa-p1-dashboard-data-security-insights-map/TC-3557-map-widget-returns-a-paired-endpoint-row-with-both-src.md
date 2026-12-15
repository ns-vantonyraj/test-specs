---
schema_version: 1
id: TC-3557
title: Map widget returns a paired-endpoint row with both src and dst geo populated
product: Advanced Analytics
feature: NAA P1 Dashboard Data Security Insights Map
component: looker-dashboards
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/dashboard_tests/data_security_insights_map/test_data_security_insights_map_dashboard_smoke.py
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_map_paired_endpoints
traceability:
  covers:
  - C49313915
  jira: []
---

## Objective

Map widget returns a paired-endpoint row with both src and dst geo populated

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send a paired (block-action) DLP alert with both src_geo_location and dst_geo_location populated (slc_/dlc_ fallback coords) | Map widget returns at least one paired-endpoint row with both src_geo_location and dst_geo_location populated |
| 2 | After the bounded ingestion wait, run the Map widget query scoped to the scenario user_prefix | — |
| 3 | Look for a row with BOTH src_geo_location and dst_geo_location populated | — |

## Expected Results

- Map widget returns at least one paired-endpoint row with both src_geo_location and dst_geo_location populated

## Notes

Migrated from TestRail C49313915. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
