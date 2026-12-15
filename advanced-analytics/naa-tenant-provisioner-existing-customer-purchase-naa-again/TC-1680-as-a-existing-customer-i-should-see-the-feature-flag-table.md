---
schema_version: 1
id: TC-1680
title: As a existing customer, I should see the feature flag table's feature flag disabled to 0 after
  deprovision
product: Advanced Analytics
feature: NAA Tenant Provisioner Existing Customer Purchase NAA again
component: naa-tenant-provisioner
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_test_naa_provisioner.py
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_create_delete
traceability:
  covers:
  - C2456817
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

As a existing customer, I should see the feature flag table's feature flag disabled to 0 after deprovision

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | DELETE /api/v1/provision/tenant {tenant_id, mp_name} → expect 200 | — |
| 2 | GET /api/v1/provision/tenant → verify tenant absent from list | — |
| 3 | (optional) S3 bucket check → verify bucket deleted (skipped if no AWS creds) | — |
| 4 | Trino query → verify all expected tables/views deleted | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2456817. Source section: NAA Tenant Provisioner > Existing Customer Purchase NAA again.
