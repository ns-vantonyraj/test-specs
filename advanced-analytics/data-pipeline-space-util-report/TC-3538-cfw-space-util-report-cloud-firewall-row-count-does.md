---
schema_version: 1
id: TC-3538
title: CFW - space_util_report CLOUD-FIREWALL row_count does not exceed NETWORK row_count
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
    name: TestDataRetention::test_cfw_row_count_not_exceed_network
traceability:
  covers:
  - C48886928
  jira: []
---

## Objective

CFW - space_util_report CLOUD-FIREWALL row_count does not exceed NETWORK row_count

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | row_count[CLOUD-FIREWALL] <= row_count[NETWORK] |
| 2 | Open the Explorer | CFW row_count is derived from COUNTIF(traffic_type IN ...) on network_v3 total rows; it is always a subset |
| 3 | Go to Monitoring > space_util_report | — |
| 4 | Add fields: space_util_report.row_count, space_util_report.event_type | — |
| 5 | Add filter: space_util_report.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: space_util_report.event_type = CLOUD-FIREWALL, NETWORK | — |
| 7 | Add filter: space_util_report.create_date_date = last 7 days | — |
| 8 | Click Run | — |
| 9 | Compare row_count values for CLOUD-FIREWALL vs NETWORK | — |

## Expected Results

- row_count[CLOUD-FIREWALL] <= row_count[NETWORK]
- CFW row_count is derived from COUNTIF(traffic_type IN ...) on network_v3 total rows; it is always a subset

## Notes

Migrated from TestRail C48886928. Source section: Data Pipeline > Space Util Report.
