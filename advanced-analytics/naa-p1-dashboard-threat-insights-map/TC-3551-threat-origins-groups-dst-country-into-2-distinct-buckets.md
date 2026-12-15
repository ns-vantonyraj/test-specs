---
schema_version: 1
id: TC-3551
title: Threat Origins groups dst_country into >=2 distinct buckets in descending count order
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
    name: TestThreatInsightsMapWidgetSmoke::test_scenario_origin_ranking
traceability:
  covers:
  - C49313908
  jira: []
---

## Objective

Threat Origins groups dst_country into >=2 distinct buckets in descending count order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send ranking events with alert_type='Malware' and distinct dst_country over >=2 codes, holding src_country constant | Widget returns >=2 distinct dst_country buckets ordered by count descending |
| 2 | Run the Threat Origins widget query scoped to the scenario user_prefix | Proves the widget groups its OWN field dst_country (not the constant paired field) — catches the Origins dst/src reversal |
| 3 | Assert >=2 distinct buckets + descending order (structural) | — |

## Expected Results

- Widget returns >=2 distinct dst_country buckets ordered by count descending
- Proves the widget groups its OWN field dst_country (not the constant paired field) — catches the Origins dst/src reversal

## Notes

Migrated from TestRail C49313908. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
