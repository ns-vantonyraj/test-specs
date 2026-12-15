---
schema_version: 1
id: TC-3888
title: mp_name verbatim storage - case-variant value (DTE-10477)
product: Advanced Analytics
feature: NAA Tenant Provisioner
component: naa-tenant-provisioner
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs: []
traceability:
  covers:
  - C51596476
  jira: []
---

## Objective

mp_name verbatim storage - case-variant value (DTE-10477)

## Preconditions

- STG01 stack. Dedicated tenant 118080 exists but is NOT provisioned. NAA Provisioner API reachable; provisioner password from vault raven/provisioner.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | If tenant 118080 is already provisioned, DELETE /provision/tenant (deprovision) and wait for propagation. | POST returns 201. The Iceberg tracking row exists and mp_name reads back EXACTLY as POSTed ('STG01-MP') - no case normalization, because downstream ETL joins are case-sensitive. Cleanup DELETE leaves the tenant deprovisioned. |
| 2 | Verify via Trino that ns_tenant_account_provisioned has NO row for tenant 118080. | — |
| 3 | POST /provision/tenant with payload {"tenant_id": "118080", "mp_name": "STG01-MP"} (case-variant of the stack's pop name). | — |
| 4 | GET /provision/tenant and confirm 118080 is in the provisioned list. | — |
| 5 | Via Trino, SELECT mp_name FROM ns_tenant_account_provisioned WHERE ns_tenant_id = 118080. | — |
| 6 | DELETE /provision/tenant (cleanup) and re-assert 118080 is absent from the provisioned list. | — |

## Expected Results

- POST returns 201. The Iceberg tracking row exists and mp_name reads back EXACTLY as POSTed ('STG01-MP') - no case normalization, because downstream ETL joins are case-sensitive. Cleanup DELETE leaves the tenant deprovisioned.

## Notes

Migrated from TestRail C51596476. Source section: NAA Tenant Provisioner.
