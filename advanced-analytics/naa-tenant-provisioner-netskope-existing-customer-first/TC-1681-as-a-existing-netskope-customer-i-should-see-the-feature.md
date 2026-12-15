---
schema_version: 1
id: TC-1681
title: As a existing Netskope Customer, I should see the feature flag table's feature flag enabled to
  1 after provision when first purchase NAA
product: Advanced Analytics
feature: NAA Tenant Provisioner Netskope Existing Customer First Purchase NAA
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
traceability:
  covers:
  - C2456818
  jira: []
runtime:
  last_run_at: '2026-12-15T20:06:00Z'
  last_result: failed
  last_duration_sec: 60.027
  consecutive_failures: 1
  flakiness_score: 0.0
  window:
    runs: 1
    failures: 1
    since: '2026-12-15'
---

## Objective

As a existing Netskope Customer, I should see the feature flag table's feature flag enabled to 1 after provision when first purchase NAA

## Preconditions

- MP Provisioned
- FF premium_reports_licensing_status = 1

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | PUT /api/v1/tenants/{tenant_id}/features/raven with feature_flag="1" | — |
| 2 | GET /api/v1/features/raven/tenants → verify tenant is in list (premium_report 2→1) | — |
| 3 | GET /api/v1/provision/tenant → verify tenant is in list (UI enabled) | — |
| 4 | Verify UI page -> Overview -> View: Advanced Analytics | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2456818. Source section: NAA Tenant Provisioner > Netskope Existing Customer First Purchase NAA.
