---
schema_version: 1
id: TC-3560
title: DLP Destination returns >=2 distinct dst_country buckets in descending count order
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
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_destination_ranking
traceability:
  covers:
  - C49313918
  jira: []
---

## Objective

DLP Destination returns >=2 distinct dst_country buckets in descending count order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send 3+ DLP alerts (action<>'allow') with distinct dst_country over >=3 ISO codes, holding src_country at one constant not in that set | Widget returns >=2 distinct country buckets ordered by count descending |
| 2 | Run the DLP Destination widget query scoped to the scenario user_prefix (alert_event.user LIKE) | Rendered country names (via country_codes lookup) are not asserted; a src/dst reversal collapses to one bucket and fails |
| 3 | Assert bucket cardinality + descending count order (structural) | — |

## Expected Results

- Widget returns >=2 distinct country buckets ordered by count descending
- Rendered country names (via country_codes lookup) are not asserted; a src/dst reversal collapses to one bucket and fails

## Notes

Migrated from TestRail C49313918. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
