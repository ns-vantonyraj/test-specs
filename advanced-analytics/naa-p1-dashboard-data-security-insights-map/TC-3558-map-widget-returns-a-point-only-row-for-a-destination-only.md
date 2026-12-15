---
schema_version: 1
id: TC-3558
title: Map widget returns a point-only row for a destination-only DLP alert (src geo empty)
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
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_map_single_endpoint
traceability:
  covers:
  - C49313916
  jira: []
---

## Objective

Map widget returns a point-only row for a destination-only DLP alert (src geo empty)

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send a destination-only DLP alert with dst_geo_location present and src_geo_location EMPTY | Map widget returns a row with dst_geo_location present and src_geo_location empty |
| 2 | Run the Map widget query scoped to the scenario user_prefix | A src/dst field reversal would populate src instead and fail the check |
| 3 | Assert dst geo present and src geo empty (DSIM Map src/dst reversal detector) | — |

## Expected Results

- Map widget returns a row with dst_geo_location present and src_geo_location empty
- A src/dst field reversal would populate src instead and fail the check

## Notes

Migrated from TestRail C49313916. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
