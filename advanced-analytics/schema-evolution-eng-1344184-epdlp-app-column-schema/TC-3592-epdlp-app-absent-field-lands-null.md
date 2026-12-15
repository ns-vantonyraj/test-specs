---
schema_version: 1
id: TC-3592
title: epdlp 'app' absent field lands NULL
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
    name: TestEpdlpAppColumn::test_epdlp_app_absent_field_lands_null
traceability:
  covers:
  - C50955391
  jira: []
---

## Objective

epdlp 'app' absent field lands NULL

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-02: an epdlp event without the `ap` field lands `app` = NULL — absence semantics unchanged by the new column. |

## Expected Results

- TC-INT-02: an epdlp event without the `ap` field lands `app` = NULL — absence semantics unchanged by the new column.

## Notes

Migrated from TestRail C50955391. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
