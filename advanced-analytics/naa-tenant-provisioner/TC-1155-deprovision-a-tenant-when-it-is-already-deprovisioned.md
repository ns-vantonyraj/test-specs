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
