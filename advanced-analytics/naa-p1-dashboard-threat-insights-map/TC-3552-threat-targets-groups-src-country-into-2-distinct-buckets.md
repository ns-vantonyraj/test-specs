---
schema_version: 1
id: TC-3552
title: Threat Targets groups src_country into >=2 distinct buckets in descending count order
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
    name: TestThreatInsightsMapWidgetSmoke::test_scenario_target_ranking
traceability:
  covers:
  - C49313909
  jira: []
---

## Objective

Threat Targets groups src_country into >=2 distinct buckets in descending count order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send ranking events with alert_type='Malware' and distinct src_country over >=2 codes, holding dst_country constant | Widget returns >=2 distinct src_country buckets ordered by count descending |
| 2 | Run the Threat Targets widget query scoped to the scenario user_prefix | Proves the widget groups src_country, not dst_country |
| 3 | Assert >=2 distinct buckets + descending order | — |

## Expected Results

- Widget returns >=2 distinct src_country buckets ordered by count descending
- Proves the widget groups src_country, not dst_country

## Notes

Migrated from TestRail C49313909. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Threat Insights Map.
