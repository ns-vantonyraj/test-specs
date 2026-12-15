---
schema_version: 1
id: TC-3542
title: SKU Deletion Retention - client_status_staging (DEVICE, 396d) DAG deletes backdated row after manual
  ns_creation_timestamp UPDATE, preserves control row
product: Advanced Analytics
feature: Data Pipeline SKU Retention
component: data-pipeline
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_sku_retention_overage_check.py
    name: TestSkuRetentionOverage::test_no_rows_past_retention_window
  - path: data_qe/tests/raven_tests/raven_sku_deletion_retention.py
    name: TestSkuDeletionRetentionClientStatus::test_seed_client_status_staging
traceability:
  covers:
  - C49033459
  jira:
  - id: ENG-1011290
    type: plan
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 40.031
  consecutive_failures: 3
  flakiness_score: 0.0
  window:
    runs: 3
    failures: 3
    since: '2026-12-15'
---

## Objective

SKU Deletion Retention - client_status_staging (DEVICE, 396d) DAG deletes backdated row after manual ns_creation_timestamp UPDATE, preserves control row

## Preconditions

- Test runs only on STG01 (module-level guard).
- Tenant has a DEVICE retention row in ns_qe_common.retention_tenant_event_limit (verified by setup_class preflight). Failure here is fail-fast before any EF POST.
- Event Forwarder /v1/clientstatus endpoint is reachable on --ef_host (DP EF, port 8080).
- icebergnaa.<dataset>.client_status_staging exists for the tenant.
- The GEF/Spark writer rewrites ns_creation_timestamp to ingest time on every row, so the backdate must be re-applied via Trino UPDATE before the DAG can act on it (the DAG filter requires BOTH DATE(timestamp) AND DATE(ns_creation_timestamp) < cutoff).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Step 1: Ingest two events, one within data retention date, one without. | The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job |
| 2 | Step 2: Both rows visible in icebergnaa.<dataset>.client_status_staging under sentinel userkey (count=2 within 30 polls of 60s). | — |
| 3 | Step 3: control row shows ns_creation_timestamp ~now; backdated row shows timestamp=2025-XX-XX but ns_creation_timestamp=2026-XX-XX | — |
| 4 | Step 4: backdated row shows both timestamp and ns_creation_timestamp ~400d in the past; control row unchanged. | — |
| 5 | Step 5: Validate the result after DAG's execution | — |

## Expected Results

- The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job

## Notes

Migrated from TestRail C49033459. Source section: Data Pipeline > SKU Retention.
