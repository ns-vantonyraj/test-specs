---
schema_version: 1
id: TC-1678
title: As a user, I should see the Tenant table status enable to 0 updated after netskope customer deprovision
product: Advanced Analytics
feature: NAA Tenant Provisioner New Customer Onboarding (Not Enabled the NAA)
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
  - C2456815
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

As a user, I should see the Tenant table status enable to 0 updated after netskope customer deprovision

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

Migrated from TestRail C2456815. Source section: NAA Tenant Provisioner > New Customer Onboarding (Not Enabled the NAA).
