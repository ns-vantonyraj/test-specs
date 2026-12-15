---
schema_version: 1
id: TC-3583
title: Alert new columns null semantics
product: Advanced Analytics
feature: Schema Evolution ENG-1352861 alert&epdlp schema evolution
component: schema-evolution
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_tenant_schema_evolution_tests.py
    name: TestTenantSchemaEvolution::test_alert_new_columns_null_semantics
traceability:
  covers:
  - C50509828
  jira: []
---

## Objective

Alert new columns null semantics

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-02 — alert event with the fields absent: other_categories/ instance_tags/ns_category_name read NULL on the alert table. Empty-array edge: an explicit empty array lands as an empty array (arrays are not string fields, so the STG01 batcher->distributor empty-string NULLing does not apply; live evidence run 38403959231). |

## Expected Results

- TC-INT-02 — alert event with the fields absent: other_categories/ instance_tags/ns_category_name read NULL on the alert table. Empty-array edge: an explicit empty array lands as an empty array (arrays are not string fields, so the STG01 batcher->distributor empty-string NULLing does not apply; live evidence run 38403959231).

## Notes

Migrated from TestRail C50509828. Source section: Schema Evolution > ENG-1352861 alert&epdlp schema evolution.
