---
schema_version: 1
id: TC-3604
title: Filter-less RBAC polling SQL shape is not rewritten
product: Advanced Analytics
feature: Trino SQL Re-Writer NAA Trino Gateway Rewriter
component: trino-sql-rewriter
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_query_optimization.py
    name: TestSuggestQueryOptimization::test_03_filter_less_rbac_polling_shape_not_rewritten
traceability:
  covers:
  - C51086852
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Filter-less RBAC polling SQL shape is not rewritten

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | Filter-less, non-suggest-shaped SQL (the RBAC staging-poll shape: no time predicate, ORDER BY data_processing_ts DESC LIMIT 1) executes cleanly — an injected time predicate would SQL-error every RBAC poll loop. |

## Expected Results

- Filter-less, non-suggest-shaped SQL (the RBAC staging-poll shape: no time predicate, ORDER BY data_processing_ts DESC LIMIT 1) executes cleanly — an injected time predicate would SQL-error every RBAC poll loop.

## Notes

Migrated from TestRail C51086852. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
