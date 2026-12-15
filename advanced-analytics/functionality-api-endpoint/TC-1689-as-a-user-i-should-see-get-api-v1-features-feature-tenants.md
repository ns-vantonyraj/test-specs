---
schema_version: 1
id: TC-1689
title: As a user, I should see GET /api/v1/features/{feature}/tenants working
product: Advanced Analytics
feature: Functionality API Endpoint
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
    name: TestNAAProvisionerExistingTenant::test_naa_feature_flag_enable_existing_tenant
traceability:
  covers:
  - C2456826
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 60.023
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

As a user, I should see GET /api/v1/features/{feature}/tenants working

## Preconditions

- A Netskope tenant without NAA raven feature provisioned.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call Update NAA Provision feature API | The Raven feature should be provisioned and set to 1 |
| 2 | curl --location --request PUT 'http://naa-provisioner.dev.us-east-1.npe.aws.nsscloud.net/api/v1/tenants/109500/features/raven?feature_flag=1' \ | — |
| 3 | --header 'Content-Type: application/json' \ | — |
| 4 | --form 'feature="1"' | — |
| 5 | Call Get NAA Provision feature API | — |
| 6 | curl --location 'http://naa-provisioner.dev.us-east-1.npe.aws.nsscloud.net/api/v1/provision/tenant' | — |

## Expected Results

- The Raven feature should be provisioned and set to 1

## Notes

Migrated from TestRail C2456826. Source section: NAA Tenant Provisioner > Functionality > API Endpoint.
