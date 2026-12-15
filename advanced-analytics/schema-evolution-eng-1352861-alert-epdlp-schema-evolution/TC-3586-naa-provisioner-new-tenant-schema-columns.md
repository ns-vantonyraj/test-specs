---
schema_version: 1
id: TC-3586
title: Naa provisioner new tenant schema columns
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
  - path: data_qe/tests/raven_tests/raven_test_naa_provisioner.py
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_new_tenant_schema_columns
traceability:
  covers:
  - C50511349
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.016
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Naa provisioner new tenant schema columns

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-SCH-02 — a freshly provisioned tenant's .alert carries ns_category_name/other_categories/instance_tags and .epdlp carries ur_normalized, with exact types, from creation — proves the provisioner S3 schema path got the naa-schema sync (existing tables got the columns via ALTER; freshly provisioned ones must be born with them). STG01 only: ENG-1352861 is deployed there; skips on stacks without the deploy. |

## Expected Results

- TC-SCH-02 — a freshly provisioned tenant's .alert carries ns_category_name/other_categories/instance_tags and .epdlp carries ur_normalized, with exact types, from creation — proves the provisioner S3 schema path got the naa-schema sync (existing tables got the columns via ALTER; freshly provisioned ones must be born with them). STG01 only: ENG-1352861 is deployed there; skips on stacks without the deploy.

## Notes

Migrated from TestRail C50511349. Source section: Schema Evolution > ENG-1352861 alert&epdlp schema evolution.
