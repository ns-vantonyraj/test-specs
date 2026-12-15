---
schema_version: 1
id: TC-3536
title: The sum_bytes_gb of the aggregated CLOUD-FIREWALL events is non-zero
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
    name: TestDataRetention::test_cfw_space_util_sum_bytes_gb_non_zero
traceability:
  covers:
  - C48880919
  jira:
  - id: ENG-1007541
    type: plan
  - id: ENG-1009962
    type: plan
---

## Objective

The sum_bytes_gb of the aggregated CLOUD-FIREWALL events is non-zero

## Preconditions

- Ingest CFW events via the data-qe repo so that network_v3 contains rows with traffic_type IN (CloudApp, Web, non-web).
- Ensure the space_util job has run and populated space_util_report for the tenant.
- Monitoring admin UA should be yes
- ns-tenant-sku-etl from Airflow should be triggered

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | space_util_report.sum_bytes_gb for CLOUD-FIREWALL event type must be greater than 0 |
| 2 | Open the Explorer | — |
| 3 | Go to Monitoring > space_util_report | — |
| 4 | Add fields: space_util_report.sum_bytes_gb, space_util_report.event_type | — |
| 5 | Add filter: space_util_report.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: space_util_report.event_type = CLOUD-FIREWALL | — |
| 7 | Add filter: space_util_report.create_date_date = last 7 days | — |
| 8 | Click Run | — |
| 9 | Also verify via AA Overview > Data Retention tooltip that CLOUD-FIREWALL shows a non-zero GB value | — |

## Expected Results

- space_util_report.sum_bytes_gb for CLOUD-FIREWALL event type must be greater than 0

## Notes

Migrated from TestRail C48880919. Source section: Data Pipeline > Space Util Report.
