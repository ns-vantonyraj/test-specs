---
schema_version: 1
id: TC-3608
title: Suggest-shaped inline explore completes within the latency budget
product: Advanced Analytics
feature: Trino SQL Re-Writer NAA Trino Gateway Rewriter
component: trino-sql-rewriter
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_query_optimization.py
    name: TestSuggestQueryOptimization::test_07_suggest_shaped_inline_explore_latency
traceability:
  covers:
  - C51086856
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Suggest-shaped inline explore completes within the latency budget

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws. Re-writer deployed for a conclusive green.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The suggest-shaped inline explore (single dimension, NO filters, limit 1000 — matching the re-writer signals) completes within the latency budget through the explore path (E2E equivalent of TC-01). |

## Expected Results

- The suggest-shaped inline explore (single dimension, NO filters, limit 1000 — matching the re-writer signals) completes within the latency budget through the explore path (E2E equivalent of TC-01).

## Notes

Migrated from TestRail C51086856. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
