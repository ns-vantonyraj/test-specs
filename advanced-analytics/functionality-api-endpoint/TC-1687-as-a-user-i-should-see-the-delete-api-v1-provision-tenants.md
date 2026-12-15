---
schema_version: 1
id: TC-1687
title: As a user, I should see the DELETE /api/v1/provision/tenants working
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
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_create_delete
traceability:
  covers:
  - C2456824
  jira: []
---

## Objective

As a user, I should see the DELETE /api/v1/provision/tenants working

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

_No steps recorded in TestRail._

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2456824. Source section: NAA Tenant Provisioner > Functionality > API Endpoint.
