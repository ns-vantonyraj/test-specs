---
schema_version: 1
id: TC-3603
title: Suggest shape with explicit time filter is not rewritten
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
    name: TestSuggestQueryOptimization::test_02_suggest_shape_with_explicit_time_filter_not_rewritten
traceability:
  covers:
  - C51086851
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Suggest shape with explicit time filter is not rewritten

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The same suggest SQL shape carrying an explicit time filter executes cleanly with a non-empty result — the re-writer never double-filters or injects a predicate on top of the user's window. |

## Expected Results

- The same suggest SQL shape carrying an explicit time filter executes cleanly with a non-empty result — the re-writer never double-filters or injects a predicate on top of the user's window.

## Notes

Migrated from TestRail C51086851. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
