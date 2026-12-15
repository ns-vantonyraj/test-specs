---
schema_version: 1
id: TC-3596
title: All exposed fields (dimensions + measures) sweep on Netskope model explores
product: Advanced Analytics
feature: DTE-10198 Looker all-fields verification sweep
component: looker-misc
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_dimension_sweep_tests.py
    name: TestLookerDimensionSweep::test_dimension_sweep
traceability:
  covers:
  - C50961461
  jira:
  - id: DTE-10198
    type: plan
---

## Objective

All exposed fields (dimensions + measures) sweep on Netskope model explores

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Run raven_looker_dimension_sweep_tests.py (naa-looker-config.yml 4th leg, STG01 tenant 35120). | Every exposed dimension queries cleanly. Known-broken fields ride a strict-xfail QUARANTINE (a quarantined field that passes is a hard failure). Non-quarantined broken fields fail the leg with per-field attribution (error-message mapping + confirming single-field re-query, bisect fallback). Pre-ENG-1375136 signature class: Looker 4xx SQL validation errors like "Column 'other_categories' is ambiguous" (ENG-1370562 / ENG-1352861). |
| 2 | For each of the 11 Netskope-model explores, enumerate exposed dimensions from the LookML metadata API and query them in chunks of 50 (limit=1, tenant filter only). | — |

## Expected Results

- Every exposed dimension queries cleanly. Known-broken fields ride a strict-xfail QUARANTINE (a quarantined field that passes is a hard failure). Non-quarantined broken fields fail the leg with per-field attribution (error-message mapping + confirming single-field re-query, bisect fallback). Pre-ENG-1375136 signature class: Looker 4xx SQL validation errors like "Column 'other_categories' is ambiguous" (ENG-1370562 / ENG-1352861).

## Notes

Migrated from TestRail C50961461. Source section: Looker functionality > DTE-10198 Looker all-fields verification sweep.
