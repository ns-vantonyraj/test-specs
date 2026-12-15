---
schema_version: 1
id: TC-1318
title: As a user, I should see the event type TRANSACTION return size bytes and row count
product: Advanced Analytics
feature: Data Pipeline Space Util Report
component: data-pipeline
owner: '@ns-mhirwani'
priority: P1
category:
- functional
test_layer: api
automation_status: manual-backlog
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_space_util_tests.py
    name: TestSpaceUtilEndToEnd::test_space_util_size_bytes_row_count_not_eql_zero
traceability:
  covers:
  - C2061275
  jira: []
---

## Objective

As a user, I should see the event type TRANSACTION return size bytes and row count

## Preconditions

- Use the event generator to generate the major event

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Use the event generator to generate the major event | The transaction event type's  size bytes and row count value should not return 0 |
| 2 | Go to the looker, with below looker query. | — |
| 3 | raven_looker_query = [ | — |
| 4 | { | — |
| 5 | **cls.raven_looker_query_based, | — |
| 6 | "model": "Monitoring", | — |
| 7 | "view": "space_util_report", | — |
| 8 | "fields": [ | — |
| 9 | "space_util_report.size_bytes", | — |
| 10 | "space_util_report.row_count", | — |
| 11 | "space_util_report.event_type", | — |
| 12 | "space_util_report.create_date_time", | — |
| 13 | "space_util_report.sum_bytes_gb", | — |
| 14 | ], | — |
| 15 | "sorts": ["space_util_report.create_date_time DESC"], | — |
| 16 | "filters": { | — |
| 17 | "space_util_report.create_date_date": TIME_FILTER, | — |
| 18 | "space_util_report.ns_tenant_id": tenant, | — |
| 19 | "space_util_report.event_type": "-NULL", | — |
| 20 | }, | — |
| 21 | } | — |
| 22 | ] | — |
| 23 | Check if the Device event type include the size bytes and row count value | — |

## Expected Results

- The transaction event type's  size bytes and row count value should not return 0

## Notes

Migrated from TestRail C2061275. Source section: Data Pipeline > Space Util Report.
