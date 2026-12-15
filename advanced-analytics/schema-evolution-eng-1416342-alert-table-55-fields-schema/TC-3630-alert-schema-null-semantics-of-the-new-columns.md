---
schema_version: 1
id: TC-3630
title: 'Alert schema: null semantics of the new columns'
product: Advanced Analytics
feature: Schema Evolution ENG-1416342 alert table 55 fields (schema evolution)
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_alert_schema_tests.py
    name: TestAlertSchemaEvolution::test_alert_schema_null_semantics
traceability:
  covers:
  - C51300125
  jira: []
---

## Objective

Alert schema: null semantics of the new columns

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-02 — alert event carrying none of the 55 raw keys (netskope_pop excepted: kept in every row, consumed by EF/geoip enrichment): every asserted new column reads NULL. Empty-array edge: cve_id: [] lands as an empty array, not NULL (arrays are not string fields, so the STG01 batcher->distributor empty-string NULLing does not apply — precedent run 38403959231 evidence). |

## Expected Results

- TC-INT-02 — alert event carrying none of the 55 raw keys (netskope_pop excepted: kept in every row, consumed by EF/geoip enrichment): every asserted new column reads NULL. Empty-array edge: cve_id: [] lands as an empty array, not NULL (arrays are not string fields, so the STG01 batcher->distributor empty-string NULLing does not apply — precedent run 38403959231 evidence).

## Notes

Migrated from TestRail C51300125. Source section: Schema Evolution > ENG-1416342 alert table 55 fields (schema evolution).
