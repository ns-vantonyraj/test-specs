---
schema_version: 1
id: TC-3588
title: Other Category dimension query — alert event
product: Advanced Analytics
feature: Looker functionality ENG-1370562 other_categories column queries
component: looker-misc
owner: '@ns-mhirwani'
priority: P2
category:
- functional
test_layer: api
automation_status: automated
automation:
  test_refs:
  - path: data_qe/tests/raven_tests/raven_looker_other_category_tests.py
    name: TestLookerOtherCategoryQuery::test_other_category_dimension_query_alert_event
traceability:
  covers:
  - C50825454
  jira: []
---

## Objective

Other Category dimension query — alert event

## Preconditions

_None recorded in TestRail._

## Test Data

```json
{}
```

## Steps

| # | Action | Expected |
|---|---|---|
| 1 | Ingest event with the scenario's ingest_overrides. | ENG-1370562 regression guard: the Other Category dimension query on the alert_event explore (fields=alert_event.other_category_name, 7-day event_timestamp_date, tenant filter — the exact failing query shape from the escalation HAR) executes and returns list results on the Looker instance. Pre-ENG-1375136 signature: Looker 4xx SQL validation error "Column 'other_categories' is ambiguous" (alert tenant tables got the same-named column from ENG-1352861 / data-eng-aws #1500). |

## Expected Results

- ENG-1370562 regression guard: the Other Category dimension query on the alert_event explore (fields=alert_event.other_category_name, 7-day event_timestamp_date, tenant filter — the exact failing query shape from the escalation HAR) executes and returns list results on the Looker instance. Pre-ENG-1375136 signature: Looker 4xx SQL validation error "Column 'other_categories' is ambiguous" (alert tenant tables got the same-named column from ENG-1352861 / data-eng-aws #1500).

## Notes

Migrated from TestRail C50825454. Source section: Looker functionality > ENG-1370562 other_categories column queries.
