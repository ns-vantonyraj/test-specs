---
schema_version: 1
id: TC-3584
title: Alert ns category name without id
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
    name: TestTenantSchemaEvolution::test_alert_ns_category_name_without_id
traceability:
  covers:
  - C50509829
  jira: []
---

## Objective

Alert ns category name without id

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-03 — P22-found edge (tenant 1263): alert event with categoryname set and categoryid absent: ns_category_name carries the value on the alert table while ns_category_id reads NULL (the name must not be blanked by the missing id). |

## Expected Results

- TC-INT-03 — P22-found edge (tenant 1263): alert event with categoryname set and categoryid absent: ns_category_name carries the value on the alert table while ns_category_id reads NULL (the name must not be blanked by the missing id).

## Notes

Migrated from TestRail C50509829. Source section: Schema Evolution > ENG-1352861 alert&epdlp schema evolution.
