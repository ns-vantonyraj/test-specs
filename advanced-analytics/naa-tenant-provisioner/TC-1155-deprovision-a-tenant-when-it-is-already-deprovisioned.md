---
schema_version: 1
id: TC-1155
title: Deprovision a tenant when it is already deprovisioned
product: Advanced Analytics
feature: NAA Tenant Provisioner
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
  - C1502630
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

Deprovision a tenant when it is already deprovisioned

## Preconditions

- An existing Netskope tenant with NAA provisioned

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call deprovisioning API | Msg: The tenant is deprovisioned |
| 2 | curl --location 'http://naa-provisioner.dev.us-east-1.npe.aws.nsscloud.net/api/v1/provision/tenant' \ | — |
| 3 | --header 'Content-Type: application/json' \ | — |
| 4 | --data '{"tenant_id": "xxxx", "mp_name": "qa01-mp-npe"}' | — |

## Expected Results

- Msg: The tenant is deprovisioned

## Notes

Migrated from TestRail C1502630. Source section: NAA Tenant Provisioner.
