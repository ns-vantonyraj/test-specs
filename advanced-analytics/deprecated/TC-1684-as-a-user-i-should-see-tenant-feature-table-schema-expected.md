---
schema_version: 1
id: TC-1684
title: As a user, I should see tenant_feature table schema expected created.
product: Advanced Analytics
feature: Deprecated
component: unassigned
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: deprecated
deprecated:
  reason: 'TestRail Deprecated section'
  since: '2026-11-25'
automation:
  test_refs: []
traceability:
  covers:
  - C2456821
  jira: []
---

## Objective

As a user, I should see tenant_feature table schema expected created.

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Provision the tenant with NAA feature. | — |
| 2 | 2-a. For GCP, access the BigQuery and check for tenant tables | — |
| 3 | 2-b. For AWS, access the Athena Query and check for tenant tables | — |
| 4 | Access Looker, then go to SQLRunnuer and check for tenant tables. | — |

## Expected Results

_Derived from the steps above._

## Notes

Migrated from TestRail C2456821. Source section: Deprecated.
