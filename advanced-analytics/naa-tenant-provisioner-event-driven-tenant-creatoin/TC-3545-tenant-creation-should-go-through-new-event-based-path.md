---
schema_version: 1
id: TC-3545
title: Tenant creation should go through new event based path for provision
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
  - C49154446
  jira: []
---

## Objective

Tenant creation should go through new event based path for provision

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Create a new tenant | Kafka topic tenant_provisioner_notification_v1 has CREATE event |
| 2 | For example: | naa-tenant-provisioner pod has corresponding tenant's logs |
| 3 | curl -X POST -H "Content-Type: application/json" -d '{ | — |
| 4 | "orgName": "dataqe", | — |
| 5 | "orgDesc": "Santaclara", | — |
| 6 | "country": "US", | — |
| 7 | "location": "SantaClara", | — |
| 8 | "state": "CA", | — |
| 9 | "hostname": "dataqe-provisioner-test03", | — |
| 10 | "custFName": "Mike", | — |
| 11 | "custLName": "Lien", | — |
| 12 | "adminEmail": "mlien@netskope.com", | — |
| 13 | "dpIP": "", | — |
| 14 | "iswiyc": "0", | — |
| 15 | "domains": [ | — |
| 16 | "stg.boomskope.com" | — |
| 17 | ], | — |
| 18 | "industry": "Technology", | — |
| 19 | "paid": "0", | — |
| 20 | "seats": "10", | — |
| 21 | "url_filtering_enabled": "1", | — |
| 22 | "fed_ramp_tenant": "0" | — |
| 23 | }' http://tenant-provisioner/rest/create/org | — |

## Expected Results

- Kafka topic tenant_provisioner_notification_v1 has CREATE event
- naa-tenant-provisioner pod has corresponding tenant's logs

## Notes

Migrated from TestRail C49154446. Source section: NAA Tenant Provisioner > Event Driven Tenant Creatoin.
