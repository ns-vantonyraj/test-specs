---
schema_version: 1
id: TC-3606
title: Wide-range explore query is not narrowed to the default window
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
    name: TestSuggestQueryOptimization::test_05_wide_range_explore_not_narrowed
traceability:
  covers:
  - C51086854
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Wide-range explore query is not narrowed to the default window

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access and ambient endpoint_event history; --public_cloud aws.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The 1-year run returns data strictly older than the 1-day run's oldest observation — the wide filter was honored end to end (monotonicity canary). Equal oldests means the ambient data cannot distinguish → explicit SKIP (inconclusive); the wide run's oldest newer than the narrow run's oldest means the window was clamped → FAIL. |

## Expected Results

- The 1-year run returns data strictly older than the 1-day run's oldest observation — the wide filter was honored end to end (monotonicity canary). Equal oldests means the ambient data cannot distinguish → explicit SKIP (inconclusive); the wide run's oldest newer than the narrow run's oldest means the window was clamped → FAIL.

## Notes

Migrated from TestRail C51086854. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
