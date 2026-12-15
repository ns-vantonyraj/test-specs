---
schema_version: 1
id: TC-3595
title: Newly provisioned tenant gets the epdlp 'app' column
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
  - path: data_qe/tests/raven_tests/raven_test_naa_provisioner.py
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_new_tenant_epdlp_app_column
traceability:
  covers:
  - C50955394
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.018
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Newly provisioned tenant gets the epdlp 'app' column

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-SCH-02 (provisioner path, in raven_test_naa_provisioner.py): a freshly provisioned scratch tenant's epdlp table carries the `app` column (varchar) from creation — the provisioner's S3 schema path got the schemaVersion 5 sync. Deploy-detected skip on the CLI tenant's epdlp table until PR #1530's rollout lands. |

## Expected Results

- TC-SCH-02 (provisioner path, in raven_test_naa_provisioner.py): a freshly provisioned scratch tenant's epdlp table carries the `app` column (varchar) from creation — the provisioner's S3 schema path got the schemaVersion 5 sync. Deploy-detected skip on the CLI tenant's epdlp table until PR #1530's rollout lands.

## Notes

Migrated from TestRail C50955394. Source section: Schema Evolution > ENG-1344184 epdlp 'app' column (schema evolution).
