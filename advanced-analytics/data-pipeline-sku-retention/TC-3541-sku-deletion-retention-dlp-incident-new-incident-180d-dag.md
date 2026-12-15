---
schema_version: 1
id: TC-3541
title: SKU Deletion Retention - dlp_incident_new (INCIDENT, 180d) DAG deletes backdated row, preserves
  control row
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
    name: TestSkuDeletionRetention::test_seed_dlp_incident_new
traceability:
  covers:
  - C49033458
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

SKU Deletion Retention - dlp_incident_new (INCIDENT, 180d) DAG deletes backdated row, preserves control row

## Preconditions

- Test runs only on STG01 (module-level guard).
- Tenant has an INCIDENT retention row in ns_qe_common.retention_tenant_event_limit (verified by setup_class preflight via _get_tenant_retention_days). If absent, the test fails fast before sending events because the DAG silently skips unconfigured (tenant, event_type) pairs.
- Kafka 'incidents' topic is reachable from the test runner.
- icebergnaa.<dataset>.dlp_incident_new exists for the tenant.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Step 1: Ingest two events, one within data retention date, one without. | The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job |
| 2 | Step 2. Both rows are visible in icebergnaa.<dataset>.dlp_incident_new under sentinel to_user (count=2 within 30 polls of 60s). | — |
| 3 | Step 3: backdated_remaining = 0 (200d-old row deleted by DAG). | — |
| 4 | Step 4: control_remaining = 1 (same-day row preserved).Failure modes that point at the DAG (not the test): backdated_remaining > 0 means the DAG missed the deletion or the row's timestamp wasn't backdated correctly; control_remaining = 0 means the DAG over-deleted same-day data. | — |

## Expected Results

- The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job

## Notes

Migrated from TestRail C49033458. Source section: Data Pipeline > SKU Retention.
