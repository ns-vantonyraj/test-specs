---
schema_version: 1
id: TC-3610
title: Parallel suggest-signature queries complete without pool saturation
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
    name: TestSuggestQueryOptimization::test_09_parallel_suggest_queries_no_quota_saturation
traceability:
  covers:
  - C51086858
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Parallel suggest-signature queries complete without pool saturation

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | All concurrent suggest-signature queries complete within the latency budget with no query cancel, timeout, or pool-saturation errors (the ENG-1314976 HOLCIM incident profile: per-user concurrency saturation on trino-compat-naa). |

## Expected Results

- All concurrent suggest-signature queries complete within the latency budget with no query cancel, timeout, or pool-saturation errors (the ENG-1314976 HOLCIM incident profile: per-user concurrency saturation on trino-compat-naa).

## Notes

Migrated from TestRail C51086858. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
