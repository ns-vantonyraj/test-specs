---
schema_version: 1
id: TC-3590
title: epdlp 'app' column schema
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
    name: TestEpdlpAppColumn::test_epdlp_app_column_schema
traceability:
  covers:
  - C50955389
  jira: []
---

## Objective

epdlp 'app' column schema

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-SCH: the STG01 tenant epdlp Iceberg table carries the `app` column with exact type varchar (information_schema.columns on icebergnaa.ns_qe_tenant_.epdlp). Post-ENG-1383062 the tables already carry `app`; PR #1530 makes it permanent (schemaVersion 5) — this guards against any rollback dropping the column while the ETL still writes it (the original incident signature in reverse). |

## Expected Results

- TC-SCH: the STG01 tenant epdlp Iceberg table carries the `app` column with exact type varchar (information_schema.columns on icebergnaa.ns_qe_tenant_.epdlp). Post-ENG-1383062 the tables already carry `app`; PR #1530 makes it permanent (schemaVersion 5) — this guards against any rollback dropping the column while the ETL still writes it (the original incident signature in reverse).

## Notes

Migrated from TestRail C50955389. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
