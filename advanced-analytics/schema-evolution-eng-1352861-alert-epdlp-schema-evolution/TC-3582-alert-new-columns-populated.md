---
schema_version: 1
id: TC-3582
title: Alert new columns populated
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
    name: TestTenantSchemaEvolution::test_alert_new_columns_populated
traceability:
  covers:
  - C50509827
  jira: []
---

## Objective

Alert new columns populated

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-01 — alert event carrying multi-element other_categories and instance_tags arrays: both columns populated on ns_qe_tenant_<id>.alert with the exact injected values (ns_category_name/ns_category_id also carry their fixture values). |

## Expected Results

- TC-INT-01 — alert event carrying multi-element other_categories and instance_tags arrays: both columns populated on ns_qe_tenant_<id>.alert with the exact injected values (ns_category_name/ns_category_id also carry their fixture values).

## Notes

Migrated from TestRail C50509827. Source section: Schema Evolution > ENG-1352861 alert&epdlp schema evolution.
