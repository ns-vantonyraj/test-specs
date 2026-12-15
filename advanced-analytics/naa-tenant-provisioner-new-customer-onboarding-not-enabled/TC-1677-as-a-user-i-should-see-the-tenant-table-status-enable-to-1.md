---
schema_version: 1
id: TC-1677
title: As a user, I should see the Tenant table status enable to 1 updated after new netskope customer
  onboard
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
  - C2456811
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

As a user, I should see the Tenant table status enable to 1 updated after new netskope customer onboard

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | POST /api/v1/provision/tenant {tenant_id, mp_name} → expect 201 | — |
| 2 | GET /api/v1/provision/tenant → verify tenant is in list | — |
| 3 | (optional) S3 bucket check → verify bucket exists (skipped if no AWS creds) | — |
| 4 | Trino query icebergnaa.information_schema.tables → verify all expected tables/views created | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2456811. Source section: NAA Tenant Provisioner > New Customer Onboarding (Not Enabled the NAA).
