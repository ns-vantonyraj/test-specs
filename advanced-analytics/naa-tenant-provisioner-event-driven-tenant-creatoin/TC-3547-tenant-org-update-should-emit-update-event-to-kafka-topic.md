---
schema_version: 1
id: TC-3547
title: Tenant org update should emit UPDATE event to kafka topic and can be observed in kafka handler
  pod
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
  - C49154448
  jira: []
---

## Objective

Tenant org update should emit UPDATE event to kafka topic and can be observed in kafka handler pod

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Call provisioner update org API | Kafka topic tenant_provisioner_notification_v1 has UPDATE event |
| 2 | For example: | — |
| 3 | curl -X POST -H 'Content-Type: application/json' -d '{ "orgname": "dataqe-new" }' "http://provisioner-pycore-clientservices-int.stg01-mp.nc4.iad0.nsscloud.net:80/org?tenantid=<tenantID>" | — |

## Expected Results

- Kafka topic tenant_provisioner_notification_v1 has UPDATE event

## Notes

Migrated from TestRail C49154448. Source section: NAA Tenant Provisioner > Event Driven Tenant Creatoin.
