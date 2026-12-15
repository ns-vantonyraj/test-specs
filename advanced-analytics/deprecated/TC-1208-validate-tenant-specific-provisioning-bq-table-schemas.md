---
schema_version: 1
id: TC-1208
title: Validate tenant specific provisioning BQ table schemas for a newly provisioned tenant
product: Advanced Analytics
feature: Deprecated
component: unassigned
owner: '@ns-mhirwani'
priority: P1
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
  - C1766111
  jira:
  - id: ENG-322305
    type: plan
  - id: ENG-329251
    type: plan
---

## Objective

Validate tenant specific provisioning BQ table schemas for a newly provisioned tenant

## Preconditions

- The tenant id should not be provisioned with DEM and AA features.

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Step 1. Call raven provisioner API to enable the DEM feature for the tenant id. | tableId                Type    Labels                    Time Partitioning                                       Clustered Fields |
| 2 | curl --location 'http://provisionervip.qa.local:6400/client/config?tenantid=4549' \ | ----------------------------------- ------- -------- ----------------------------------------------------- -------------------------------------------------------- |
| 3 | --header 'Content-Type: application/json' \ | a. backrtt_staging_v2                  TABLE            DAY (field: message_time, expirationMs: 3024000000)   message_time, ns_tenant_id, pop, app |
| 4 | --data '{ "digital_experience_monitoring": "2" }' | b. frontrtt_staging_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    messageTime, ns_tenant_id, pop, access_method |
| 5 | Step 2. Access the raven provisioner instance for the tenant id and check for below tables. | c. npa_pub_metric_v4                   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, name |
| 6 | tableId                Type    Labels                    Time Partitioning                                       Clustered Fields | d. nsclient_version_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, hostname |
| 7 | ----------------------------------- ------- -------- ----------------------------------------------------- -------------------------------------------------------- | e. tenant_resource_status_joined_v4    VIEW |
| 8 | a. backrtt_staging_v2                  TABLE            DAY (field: message_time, expirationMs: 3024000000)   message_time, ns_tenant_id, pop, app | f. tenant_resource_status_staging_v4   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, service_name, resource_identity, popname |
| 9 | b. frontrtt_staging_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    messageTime, ns_tenant_id, pop, access_method | g. tunnel_active_endpoint_staging_v2   TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop |
| 10 | c. npa_pub_metric_v4                   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, name | h. tunnel_active_flow_staging_v2       TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop |
| 11 | d. nsclient_version_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, hostname | i. user_add_events_v1                  TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, access_method |
| 12 | e. tenant_resource_status_joined_v4    VIEW | — |
| 13 | f. tenant_resource_status_staging_v4   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, service_name, resource_identity, popname | — |
| 14 | g. tunnel_active_endpoint_staging_v2   TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop | — |
| 15 | h. tunnel_active_flow_staging_v2       TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop | — |
| 16 | i. user_add_events_v1                  TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, access_method | — |

## Expected Results

- tableId                Type    Labels                    Time Partitioning                                       Clustered Fields
- ----------------------------------- ------- -------- ----------------------------------------------------- --------------------------------------------------------
- a. backrtt_staging_v2                  TABLE            DAY (field: message_time, expirationMs: 3024000000)   message_time, ns_tenant_id, pop, app
- b. frontrtt_staging_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    messageTime, ns_tenant_id, pop, access_method
- c. npa_pub_metric_v4                   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, name
- d. nsclient_version_v1                 TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, hostname
- e. tenant_resource_status_joined_v4    VIEW
- f. tenant_resource_status_staging_v4   TABLE            DAY (field: timestamp, expirationMs: 3024000000)      ns_tenant_id, service_name, resource_identity, popname
- g. tunnel_active_endpoint_staging_v2   TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop
- h. tunnel_active_flow_staging_v2       TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, source, tunnel_site_id, pop
- i. user_add_events_v1                  TABLE            DAY (field: messageTime, expirationMs: 3024000000)    ns_tenant_id, access_method

## Notes

Migrated from TestRail C1766111. Source section: Deprecated.
