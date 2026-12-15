---
schema_version: 1
id: TC-3587
title: Naa provisioner new tenant aig v110 schema columns
product: Advanced Analytics
feature: ENG-1359072 aig schema evolution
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
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_new_tenant_aig_v110_schema_columns
traceability:
  covers:
  - C50728681
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.022
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Naa provisioner new tenant aig v110 schema columns

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-SCH-02 — a freshly provisioned tenant's aig table carries all six AIG v1.10 columns with exact types (4 bigint + 2 varchar), from creation — proves the provisioner S3 schema path got the naa-schema v3 sync (existing tables got the columns via ALTER; freshly provisioned ones must be born with them). Deploy-detected skip: until the ENG-1359072 rollout reaches a stack the case skips rather than fails (the file is on the naa_pdv_cases roster). Lives in raven_test_naa_provisioner.py. |

## Expected Results

- TC-SCH-02 — a freshly provisioned tenant's aig table carries all six AIG v1.10 columns with exact types (4 bigint + 2 varchar), from creation — proves the provisioner S3 schema path got the naa-schema v3 sync (existing tables got the columns via ALTER; freshly provisioned ones must be born with them). Deploy-detected skip: until the ENG-1359072 rollout reaches a stack the case skips rather than fails (the file is on the naa_pdv_cases roster). Lives in raven_test_naa_provisioner.py.

## Notes

Migrated from TestRail C50728681. Source section: Schema Evolution > ENG-1359072 aig schema evolution.
