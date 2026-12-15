---
schema_version: 1
id: TC-3632
title: Newly provisioned tenant gets the 55 alert columns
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
  - path: data_qe/tests/raven_tests/raven_test_naa_provisioner.py
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_new_tenant_alert_eng1416342_columns
traceability:
  covers:
  - C51300127
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.03
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

Newly provisioned tenant gets the 55 alert columns

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | TC-SCH-01 — a freshly provisioned tenant's alert table carries a representative sample of the 55 new event_alert columns from creation (process_name varchar, cve_id array(varchar), sessionid bigint, dlp_scan_failed boolean, initial_action_time timestamp) — the provisioner S3 schema path got the schemaVersion 6 sync. Missing -> SKIP until the data-eng-aws PR #1605 rollout lands (deploy-detected gate; first post-deploy run must show GREEN). |

## Expected Results

- TC-SCH-01 — a freshly provisioned tenant's alert table carries a representative sample of the 55 new event_alert columns from creation (process_name varchar, cve_id array(varchar), sessionid bigint, dlp_scan_failed boolean, initial_action_time timestamp) — the provisioner S3 schema path got the schemaVersion 6 sync. Missing -> SKIP until the data-eng-aws PR #1605 rollout lands (deploy-detected gate; first post-deploy run must show GREEN).

## Notes

Migrated from TestRail C51300127. Source section: Schema Evolution > ENG-1416342 alert table 55 fields (schema evolution).
