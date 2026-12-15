---
schema_version: 1
id: TC-1690
title: As a user, I should see GET /api/v1/tenants/{tenant_id}/features/{feature}/feature_flag working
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
  - C2456827
  jira: []
---

## Objective

As a user, I should see GET /api/v1/tenants/{tenant_id}/features/{feature}/feature_flag working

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

Migrated from TestRail C2456827. Source section: NAA Tenant Provisioner > Functionality > API Endpoint.
