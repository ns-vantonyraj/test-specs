---
schema_version: 1
id: TC-3563
title: DLP Profiles returns exact dlp_profile value strings in relative order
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
    name: TestDataSecurityInsightsMapWidgetSmoke::test_widget_profile_ranking
traceability:
  covers:
  - C49313921
  jira: []
---

## Objective

DLP Profiles returns exact dlp_profile value strings in relative order

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Send DLP alerts with distinct dlp_profile values | Widget returns the expected dlp_profile values in the expected relative order |
| 2 | Run the DLP Profiles widget query scoped to the scenario user_prefix | — |
| 3 | Assert exact value-string presence + relative order | — |

## Expected Results

- Widget returns the expected dlp_profile values in the expected relative order

## Notes

Migrated from TestRail C49313921. Source section: Looker functionality > Dashboard (Netskope Lib) > NAA P1 Dashboard > Data Security Insights Map.
