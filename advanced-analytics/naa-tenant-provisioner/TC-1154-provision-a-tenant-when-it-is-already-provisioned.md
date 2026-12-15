---
schema_version: 1
id: TC-1154
title: Provision a tenant when it is already provisioned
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
  - C1502629
  jira: []
---

## Objective

Provision a tenant when it is already provisioned

## Preconditions

- An existing Netskope tenant

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call NAA Provisioner API: POST /api/v1/provision/tenant | Message: The tenant is already provisioned |
| 2 | curl --location 'http://naa-provisioner.dev.us-east-1.npe.aws.nsscloud.net/api/v1/provision/tenant' \ | — |
| 3 | --header 'Content-Type: application/json' \ | — |
| 4 | --data '{"tenant_id": "xxxx", "mp_name": "qa01-mp-npe"}' | — |

## Expected Results

- Message: The tenant is already provisioned

## Notes

Migrated from TestRail C1502629. Source section: NAA Tenant Provisioner.
