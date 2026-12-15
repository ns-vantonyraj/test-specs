---
schema_version: 1
id: TC-3534
title: The size_bytes of the aggregated CLOUD-FIREWALL events is non-zero
product: Advanced Analytics
feature: Data Pipeline Space Util Report
component: data-pipeline
owner: '@ns-mhirwani'
priority: P3
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_retention_tests.py
    name: TestDataRetention::test_cfw_space_util_size_bytes_non_zero
traceability:
  covers:
  - C48873508
  jira:
  - id: ENG-1007541
    type: plan
  - id: ENG-1009962
    type: plan
---

## Objective

The size_bytes of the aggregated CLOUD-FIREWALL events is non-zero

## Preconditions

- Ingest CFW events via the data-qe repo so that network_v3 contains rows with traffic_type IN (CloudApp, Web, non-web).
- Ensure the space_util job has run and populated space_util_report for the tenant.
- Monitoring admin UA should be yes

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | space_util_report.size_bytes for CLOUD-FIREWALL event type must be greater than 0 |
| 2 | Open the Explorer | — |
| 3 | Go to Monitoring > space_util_report | — |
| 4 | Add fields: space_util_report.size_bytes, space_util_report.row_count, space_util_report.event_type | — |
| 5 | Add filter: space_util_report.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: space_util_report.event_type = CLOUD-FIREWALL | — |
| 7 | Add filter: space_util_report.create_date_date = last 7 days | — |
| 8 | Click Run | — |

## Expected Results

- space_util_report.size_bytes for CLOUD-FIREWALL event type must be greater than 0

## Notes

Migrated from TestRail C48873508. Source section: Data Pipeline > Space Util Report.
