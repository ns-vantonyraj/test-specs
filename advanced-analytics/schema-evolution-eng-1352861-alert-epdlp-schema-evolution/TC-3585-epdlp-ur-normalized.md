---
schema_version: 1
id: TC-3585
title: Epdlp ur normalized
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
    name: TestTenantSchemaEvolution::test_epdlp_ur_normalized
traceability:
  covers:
  - C50509830
  jira: []
---

## Objective

Epdlp ur normalized

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-INT-04 — the pipeline derives ur_normalized from the event's user (live evidence run 38403959231: the event's own ur_normalized literal is replaced); for a lowercase user the derived value equals lower(user), exactly what the P21 workaround computed. Both rows (event field present and absent) land the derived value — the P21 drop-ready condition. |

## Expected Results

- TC-INT-04 — the pipeline derives ur_normalized from the event's user (live evidence run 38403959231: the event's own ur_normalized literal is replaced); for a lowercase user the derived value equals lower(user), exactly what the P21 workaround computed. Both rows (event field present and absent) land the derived value — the P21 drop-ready condition.

## Notes

Migrated from TestRail C50509830. Source section: Schema Evolution > ENG-1352861 alert&epdlp schema evolution.
