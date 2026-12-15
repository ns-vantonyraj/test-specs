---
schema_version: 1
id: TC-3591
title: epdlp 'app' value populated from the ingested event
product: Advanced Analytics
feature: Schema Evolution ENG-1344184 epdlp 'app' column (schema evolution)
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_epdlp_app_column_tests.py
    name: TestEpdlpAppColumn::test_epdlp_app_value_populated_from_ap
traceability:
  covers:
  - C50955390
  jira: []
---

## Objective

epdlp 'app' value populated from the ingested event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-01: an epdlp event carrying the top-level `ap` field lands its exact value in the tenant epdlp table's `app` column (the ETL writer mapping — the ENG-1383062 failure mode). Run-scoped isolation user + per-row computer_name targeting, recent-window guarded. |

## Expected Results

- TC-INT-01: an epdlp event carrying the top-level `ap` field lands its exact value in the tenant epdlp table's `app` column (the ETL writer mapping — the ENG-1383062 failure mode). Run-scoped isolation user + per-row computer_name targeting, recent-window guarded.

## Notes

Migrated from TestRail C50955390. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
