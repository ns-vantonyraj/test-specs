---
schema_version: 1
id: TC-3609
title: Regular filtered explore is unaffected by the re-writer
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
    name: TestSuggestQueryOptimization::test_08_regular_filtered_explore_unaffected
traceability:
  covers:
  - C51086857
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Regular filtered explore is unaffected by the re-writer

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | A regular explore carrying an explicit event_timestamp_date filter (every standard NAA suite query) executes and returns results unchanged — explore and dashboard results remain unchanged (ENG-1343437 acceptance). |

## Expected Results

- A regular explore carrying an explicit event_timestamp_date filter (every standard NAA suite query) executes and returns results unchanged — explore and dashboard results remain unchanged (ENG-1343437 acceptance).

## Notes

Migrated from TestRail C51086857. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
