---
schema_version: 1
id: TC-3539
title: CFW - Non-CFW event types unaffected after CLOUD-FIREWALL fix in space_util_report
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
    name: TestDataRetention::test_non_cfw_event_types_displayed
traceability:
  covers:
  - C48886929
  jira: []
---

## Objective

CFW - Non-CFW event types unaffected after CLOUD-FIREWALL fix in space_util_report

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Navigate to Looker | For each of NETWORK, PAGE, APPLICATION, DEVICE, ALERTS, INCIDENT: |
| 2 | Open the Explorer | size_bytes > 0 |
| 3 | Go to Monitoring > space_util_report | row_count > 0 |
| 4 | Add fields: space_util_report.size_bytes, space_util_report.row_count, space_util_report.event_type | The fix must not regress the else branch (get_table_metadata) for non-CFW event types |
| 5 | Add filter: space_util_report.ns_tenant_id = <tenant_id> | — |
| 6 | Add filter: space_util_report.event_type = NETWORK, PAGE, APPLICATION, DEVICE, ALERTS, INCIDENT | — |
| 7 | Add filter: space_util_report.create_date_date = last 7 days | — |
| 8 | Click Run | — |
| 9 | Confirm each event type has size_bytes > 0 and row_count > 0 | — |

## Expected Results

- For each of NETWORK, PAGE, APPLICATION, DEVICE, ALERTS, INCIDENT:
- size_bytes > 0
- row_count > 0
- The fix must not regress the else branch (get_table_metadata) for non-CFW event types

## Notes

Migrated from TestRail C48886929. Source section: Data Pipeline > Space Util Report.
