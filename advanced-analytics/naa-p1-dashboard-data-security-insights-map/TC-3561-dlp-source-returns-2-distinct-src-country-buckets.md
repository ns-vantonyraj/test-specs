---
schema_version: 1
id: TC-3561
title: DLP Source returns >=2 distinct src_country buckets in descending count order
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
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_source_ranking
traceability:
  covers:
  - C49313919
  jira: []
---

## Objective

DLP Source returns >=2 distinct src_country buckets in descending count order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send 3+ DLP alerts (action<>'allow') with distinct src_country over >=3 ISO codes, holding dst_country at one constant | Widget returns >=2 distinct src_country buckets ordered by count descending |
| 2 | Run the DLP Source widget query scoped to the scenario user_prefix | >=2 distinct buckets proves the widget groups src_country, not dst_country |
| 3 | Assert >=2 distinct buckets + descending order | — |

## Expected Results

- Widget returns >=2 distinct src_country buckets ordered by count descending
- >=2 distinct buckets proves the widget groups src_country, not dst_country

## Notes

Migrated from TestRail C49313919. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
