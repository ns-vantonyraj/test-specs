---
schema_version: 1
id: TC-3537
title: CFW - space_util_report CLOUD-FIREWALL size_bytes does not exceed NETWORK size_bytes
product: Advanced Analytics
feature: Data Pipeline Space Util Report
component: data-pipeline
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: e2e
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_retention_tests.py
    name: TestDataRetention::test_cfw_size_bytes_not_exceed_network
traceability:
  covers:
  - C48886927
  jira: []
---

## Objective

CFW - space_util_report CLOUD-FIREWALL size_bytes does not exceed NETWORK size_bytes

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | size_bytes[CLOUD-FIREWALL] <= size_bytes[NETWORK] |
| 2 | Open the Explorer | CFW data lives inside network_v3; the ratio-based estimate cannot exceed the total network_v3 size |
| 3 | Go to Monitoring > space_util_report | — |
| 4 | Add fields: space_util_report.size_bytes, space_util_report.event_type | — |
| 5 | Add filter: space_util_report.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: space_util_report.event_type = CLOUD-FIREWALL, NETWORK | — |
| 7 | Add filter: space_util_report.create_date_date = last 7 days | — |
| 8 | Click Run | — |
| 9 | Compare size_bytes values for CLOUD-FIREWALL vs NETWORK | — |

## Expected Results

- size_bytes[CLOUD-FIREWALL] <= size_bytes[NETWORK]
- CFW data lives inside network_v3; the ratio-based estimate cannot exceed the total network_v3 size

## Notes

Migrated from TestRail C48886927. Source section: Data Pipeline > Space Util Report.
