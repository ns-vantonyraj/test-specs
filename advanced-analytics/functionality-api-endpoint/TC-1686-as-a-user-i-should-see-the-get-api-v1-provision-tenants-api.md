---
schema_version: 1
id: TC-1686
title: As a user, I should see the GET /api/v1/provision/tenants  /api/v1/provision/tenants  to get all
  provisioned tenant Ids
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
    name: TestNAAProvisionerNewTenant::test_naa_provisioner_feature_flag_cycle
  - path: data_qe/tests/raven_tests/raven_test_naa_provisioner.py
    name: TestNAAProvisionerExistingTenant::test_naa_feature_flag_enable_existing_tenant
traceability:
  covers:
  - C2456823
  jira: []
---

## Objective

As a user, I should see the GET /api/v1/provision/tenants  /api/v1/provision/tenants  to get all provisioned tenant Ids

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

Migrated from TestRail C2456823. Source section: NAA Tenant Provisioner > Functionality > API Endpoint.
