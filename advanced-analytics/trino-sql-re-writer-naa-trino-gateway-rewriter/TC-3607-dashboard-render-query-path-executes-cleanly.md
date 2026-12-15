---
schema_version: 1
id: TC-3607
title: Dashboard render query path executes cleanly
product: Advanced Analytics
feature: Trino SQL Re-Writer NAA Trino Gateway Rewriter
component: trino-sql-rewriter
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_query_optimization.py
    name: TestSuggestQueryOptimization::test_06_dashboard_widget_query_unaffected
traceability:
  covers:
  - C51086855
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Dashboard render query path executes cleanly

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker access and at least one shipped dashboard present (candidates: Endpoint Events Dashboard, Network Admin, Transaction Events - Activity Summary); --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | A dashboard render task completes — the render path executes the dashboard's tiles server-side and must be unaffected by the re-writer. Fails only when every candidate dashboard fails to render (the gateway-bug signature); individual broken dashboards are logged and skipped. |

## Expected Results

- A dashboard render task completes — the render path executes the dashboard's tiles server-side and must be unaffected by the re-writer. Fails only when every candidate dashboard fails to render (the gateway-bug signature); individual broken dashboards are logged and skipped.

## Notes

Migrated from TestRail C51086855. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
