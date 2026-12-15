---
schema_version: 1
id: TC-3546
title: Tenant deletion should go through new event based path for deprovision
product: Advanced Analytics
feature: NAA Tenant Provisioner Event Driven Tenant Creatoin
component: naa-tenant-provisioner
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: not-automatable
not_automatable_reason: TestRail marks this case not automatable (custom_automatable=0); the original
  reason was not recorded.
automation:
  test_refs: []
traceability:
  covers:
  - C49154447
  jira: []
---

## Objective

Tenant deletion should go through new event based path for deprovision

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call tenant deletion API | Kafka topic tenant_provisioner_notification_v1 has DELETE event |
| 2 | For example: | naa-tenant-deprovision-kafka-handler pod has corresponding tenant's logs |
| 3 | curl -X DELETE -H 'content-type: application/json' "http://deprovisioner.stg01-mp.nc4.iad0.nsscloud.net/tenant/<tenantID>" | — |

## Expected Results

- Kafka topic tenant_provisioner_notification_v1 has DELETE event
- naa-tenant-deprovision-kafka-handler pod has corresponding tenant's logs

## Notes

Migrated from TestRail C49154447. Source section: NAA Tenant Provisioner > Event Driven Tenant Creatoin.
