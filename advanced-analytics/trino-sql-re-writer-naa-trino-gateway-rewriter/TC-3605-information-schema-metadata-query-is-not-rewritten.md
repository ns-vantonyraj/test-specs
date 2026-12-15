---
schema_version: 1
id: TC-3605
title: information_schema metadata query is not rewritten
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
    name: TestSuggestQueryOptimization::test_04_information_schema_metadata_query_not_rewritten
traceability:
  covers:
  - C51086853
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

information_schema metadata query is not rewritten

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The information_schema metadata query executes cleanly — metadata queries have no time column, so an injected time predicate must never be applied (it would break every table-existence check). |

## Expected Results

- The information_schema metadata query executes cleanly — metadata queries have no time column, so an injected time predicate must never be applied (it would break every table-existence check).

## Notes

Migrated from TestRail C51086853. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
