---
schema_version: 1
id: TC-3602
title: Suggest-signature query (no time filter) completes within the latency budget
product: Advanced Analytics
feature: Trino SQL Re-Writer NAA Trino Gateway Rewriter
component: trino-sql-rewriter
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_query_optimization.py
    name: TestSuggestQueryOptimization::test_01_suggest_signature_query_latency
traceability:
  covers:
  - C51086850
  jira:
  - id: ENG-1343437
    type: plan
  - id: DTE-10256
    type: plan
---

## Objective

Suggest-signature query (no time filter) completes within the latency budget

## Preconditions

- AWS NAA tenant (STG01 35120) with Looker/Trino access. Re-writer deployed to the tier for a conclusive green; pre-deploy green is inconclusive (TESTPLAN §3.3).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | — | The suggest-signature query returns data in under the latency budget (600 s default, SUGGEST_LATENCY_BUDGET env override) — the re-writer bounds the scan so a full-table scan cannot occur (ENG-1343437 acceptance: no full-table scan). |

## Expected Results

- The suggest-signature query returns data in under the latency budget (600 s default, SUGGEST_LATENCY_BUDGET env override) — the re-writer bounds the scan so a full-table scan cannot occur (ENG-1343437 acceptance: no full-table scan).

## Notes

Migrated from TestRail C51086850. Source section: Trino SQL Re-Writer > NAA Trino Gateway Rewriter.
