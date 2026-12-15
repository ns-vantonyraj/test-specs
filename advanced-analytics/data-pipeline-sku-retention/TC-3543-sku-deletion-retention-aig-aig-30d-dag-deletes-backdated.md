---
schema_version: 1
id: TC-3543
title: SKU Deletion Retention - aig (AIG, 30d) DAG deletes backdated row, preserves control row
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
    name: TestSkuDeletionRetentionAig::test_seed_aig
traceability:
  covers:
  - C49033460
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

SKU Deletion Retention - aig (AIG, 30d) DAG deletes backdated row, preserves control row

## Preconditions

- Test runs only on STG01 (module-level guard).
- Tenant has an AIG retention row in ns_qe_common.retention_tenant_event_limit (verified by setup_class preflight). Failure here is fail-fast before any OTLP send.
- mp Event Forwarder gRPC endpoint reachable on --ef_host (mpeventforwarder), default port 50051; resolves via stack.host('mpeventforwarder') if --ef_host is not given.
- icebergnaa.<dataset>.aig exists for the tenant.
- DAG filter is DATE(x_cs_timestamp) < cutoff only — there is NO ns_creation_timestamp clause for aig, so producer-side backdate via AIGTransactionGeneratorV2(start_time=...) is sufficient (no manual UPDATE needed).

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Step 1: Ingest two events, one within data retention date, one without. | The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job |
| 2 | Step 2. Both rows visible in icebergnaa.<dataset>.aig under sentinel x_aig_gateway_id (count=2 within 30 polls of 60s). | — |
| 3 | Step 3: control row shows x_cs_timestamp = now; backdated row shows x_cs_timestamp ~50d in the past — confirms the OTLP gRPC path did not rewrite the producer-side timestamp. | — |
| 4 | Step 4. Validate both events after the DAG job's execution | — |

## Expected Results

- The event within data retention date should persist while the other one should be removed by the sku_delete_tenant_data AWS DAG job

## Notes

Migrated from TestRail C49033460. Source section: Data Pipeline > SKU Retention.
